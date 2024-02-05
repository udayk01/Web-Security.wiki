This lab contains a blind SQL injection vulnerability. The application uses a tracking cookie for analytics, and performs a SQL query containing the value of the submitted cookie.

The results of the SQL query are not returned, and the application does not respond any differently based on whether the query returns any rows. If the SQL query causes an error, then the application returns a custom error message.

The database contains a different table called users, with columns called username and password. You need to exploit the blind SQL injection vulnerability to find out the password of the administrator user.

To solve the lab, log in as the administrator user.

> Modify the TrackingId cookie, appending a single quotation mark to it, 

>> TrackingId=jrtdI9CBPX0Fm3Ob'

![image](https://github.com/udayk01/Web-Security/assets/52235763/30fe2658-f5d6-45ec-9e7b-0b4d10cb5b81)

> Changing it to two quotation marks:

>> TrackingId=jrtdI9CBPX0Fm3Ob''

> Verify that the error disappears. This suggests that a syntax error (in this case, the unclosed quotation mark) is having a detectable effect on the response.

![image](https://github.com/udayk01/Web-Security/assets/52235763/9aadc875-b254-4885-ab6c-2cc1aa73c371)

>> TrackingId=jrtdI9CBPX0Fm3Ob'||(SELECT '')||'

> In this case, notice that the query still appears to be invalid. This may be due to the database type - hence we try specifying a predictable table name in the query.

![image](https://github.com/udayk01/Web-Security/assets/52235763/ad5a88f4-abf0-4a47-b6cc-1444a6ff4079)

>> TrackingId=jrtdI9CBPX0Fm3Ob'||(SELECT '' FROM dual)||'

> As we can no longer receive an error, this indicates that the target is probably using an Oracle database, which requires all SELECT statements to explicitly specify a table name.

![image](https://github.com/udayk01/Web-Security/assets/52235763/d5f8e569-f336-49b4-9495-c1fe38244e19)




