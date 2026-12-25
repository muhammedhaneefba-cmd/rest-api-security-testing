# API Auth and IDOR Testing Checklist

## Authentication
- Check login with wrong password. It should fail.
- Check if tokens expire after logout.
- Check if old tokens work after password change.
- Check OTP limits. Try wrong OTP many times.
- Check password reset link. It should work only once.

## Authorization and IDOR
- Create two test accounts. Use only your own accounts.
- Note the user ID and object IDs for both accounts.
- Change the ID in the request to the other account ID.
- Check if you can view or edit the other account data.
- Test GET, PUT, PATCH and DELETE methods.
- Check admin API routes with a normal user token.
- Remove the token and repeat the request.

## Notes
- Test only in scope programs.
- Stop if you see real user data.
- Save request and response for the report.
- Write clear steps to reproduce the issue.
