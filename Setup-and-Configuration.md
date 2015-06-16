# FMAuthenticator: Setup and Configuration

To configure your database for use with FMAuthenticator, following these instructions.

1. Import the FMAuthenticator table from the demo file.

    The FMAuthenticator table is used to store supplementary information about the database's users.

2. Add records to the FMAuthenticator table.

    For each user that you want to authenticate, add a record to the FMAuthenticator table. A list of fields in the table, and their purpose, is displayed below.

    Field  | Description
    ------------- | -------------
    Account_Name  | This should match the user's FileMaker Account Name. The field is setup to prevent duplicate values, and a value is required.
    Email_Address  | The e-mail address to send authentication codes to when this user logs in. You can use standard email addresses, or an email address that can be used to send a text message to a phone using an SMS gateway. For help with determining a user's SMS gateway address, click here. If you want to send authentication codes to multiple addresses, separate them with a comma. ex: test@example.com, 5555551212@txt.att.net
    Allow_Bypass | Use this field to indicate that the user should be allowed to bypass the two-factor authentication process. By default, the field is set to a value of 0. Set it to 1 to allow the user to bypass 2FA.

    Note: An additional field, "Code_Entered" is also in the FMAuthenticator table. This is a global field, and is used by the FMAuthenticator script.

3. Import the FMAuthenticator script from the demo file.

    Review the imported script, and adjust any script steps that are showing errors. There are two steps in particular that can break:

    - The first "Show Custom Dialog" script step, located near the comment that reads, "Ask the user for the override code."
    - The "Show Custom Dialog" script step that is located near the comment that reads, "Prompt the user for the code."

    In both cases, the "Input Field #1" script step option should reference the "FMAuthenticator::Code_Entered" field.

4. Review and set FMAuthenticator's settings.

    You can easily configure FMAuthenticator by adjusting the "Set Variable" steps in the FMAuthenticator script. Here is a list of the settings, what they control, default values, and notes.

    Setting  | Description | Default Value
    -------- | ----------- | -------------
    service_override_code | This is the code that full access users can enter if they want to log into the database without 2FA. The login and hold Option+Shift (Mac) or Alt+Shift (Windows), and will be asked for this code. | FM2FAOverride!