The authentication response is passed to the response queue in the following format:

**Successful authentication**:
`{'username': 'reggie@mycompany.com', 'device-token': 'c82JQIW4fMs:APA91bG-GnsU9j7gxf3rffindSM3LawA-dEEipjePRRcNNe2kTkgb4pHq7WSr6L1G-st7_IaFRosp9N-TT3r8moqONwzabcLTPBfqyAZAPaVbtVWofXGryLIy1aVXFTlgwe1ra-YMuQ6', 'role': 'Employee', 'auth': 'true', 'name': 'noname'}`

The `'role'` key can have following values:
1. `Manager`: The user with the given username is a Manager.
2. `Employee`: The user with the given username is an Employee.
3. `None`: The user does not exist in the system.

The `'auth'` key indicates whether the authentication was success or not. It can be either `true` (for success) and `false` (for fail).