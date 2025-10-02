# Session Hijacking Prevention Notes

This document outlines the flow of login, logout, and request validation with enhanced security against session hijacking.

---

## 1. Login Flow (First-Time User Login)

1. **Credential Verification**  
   - If the user ID and password match in the database, proceed.

2. **Clear Existing Cookies**  
   - All previous cookies (device IDs) are cleared.

3. **Regenerate Session**  
   - The previous session is invalidated.  
   - A new session is assigned using:
     ```python
     current_app.session_interface.regenerate(session)
     ```
   - This ensures that a hijacker holding the old session cannot reuse it.  
   - If the hijacker tries, they will get logged out because their session is no longer valid.

4. **Login the User**  
   - The user is logged in with `login_user(user)`.

5. **Store User Details in Session**  
   - Store relevant details like `org_id`, `profileImage`, `teamList`, `notifications`, etc.

6. **Generate Session Device ID and Value**  
   - Create a unique key-value pair using `uuid`:
     - `session_device_id` → stored in **session**.
     - `session_device_value` → stored in **session**.
   - Save them in **cookies** as well.

7. **Generate 10 Random Device IDs**  
   - Generate 10 unique key-value pairs using `uuid`.  
   - Save them in cookies.  
   - Only one is the real `device_id` and `device_value`.  
   - This makes it harder for a hijacker to identify the real pair, since the server will validate the correct one.

8. **Set Cookie Expiry**  
   - Expiry is set to **1 year**.  
   - If the user does not log out, cookies remain valid for up to a year.  
   - After expiry, re-login is required.  
   - On every login, previous cookies are cleared and new ones are generated.

9. **Return Response**  
   - User is successfully logged in with secure session and cookies.

---

## 2. Logout Flow

1. **Clear and Invalidate Session**  
   - The session is cleared and invalidated.

2. **Clear Cookies**  
   - All cookies are deleted.

3. **Logout User**  
   - Call `logout_user()` to log out the user.

4. **Send Response**  
   - Redirect user to login page.

---

## 3. Request Validation (Middleware / Filter Check)

- **Case 1: User Not Logged In**
  - If accessing an **authenticated page**:
    - Redirect to login page.
  - If accessing **login/register page**:
    - Allow access (no redirect).

- **Case 2: User Logged In**
  1. **Retrieve Device ID & Value from Session**.
     
  2. **Backward Compatibility Check**  
     - If device ID and value are not present in session:
       - Assume user logged in before this feature was added.
       - Allow normal access (no restriction).
       - On next login, the secure flow will apply.

  3. **Retrieve Device Value from Cookies**  
     - Use the `session_device_id` to fetch device value from cookies.

  4. **Validation**
     - If device ID does **not exist** in cookies:
       - Redirect to login page.
     - Else:
       - Compare session device value with cookies device value.
       - If **matched** → allow access.  
       - If **not matched** → redirect to login page.

---

## Summary

- **Login**: Clears old data, regenerates session, sets secure device IDs + multiple fake IDs.  
- **Logout**: Clears session and cookies.  
- **Request Check**: Validates session + device IDs, ensures backward compatibility, and blocks hijacked sessions.
