## Login

<table>
    <tr>
        <th>Test ID</th>
        <th>Test description</th>
        <th>Pre Condition</th>
        <th>Test Steps</th>
        <th>Test Data (inputs)</th>
        <th>Expected Results</th>
        <th>Actual results</th>
        <th>Pass / Fail</th>
    </tr>
    <tr>
        <td>1</td>
        <td>Login functionlity</td>
        <td>User exist in the database</td>
        <td><ol>
        <li>Open CRM system</li>
        <li>Navigate to Login page</li>
        <li>Enter a valid credintials</li>
        <li>Click Login button</li>
        </ol></td>
        <td>• <strong>Username</strong>:A unique identifier for the user.<br />
            • <strong>Password</strong>:A password chosen by the user.<br />
            </td>
        <td>User is succssefuly logged in and redirected to the home page</td>
        <td></td>
        <td></td>
    </tr>
</table>

## User Account Creation

<table>
    <tr>
        <th>Test ID</th>
        <th>Test description</th>
        <th>Pre Condition</th>
        <th>Test Steps</th>
        <th>Test Data (inputs)</th>
        <th>Expected Results</th>
        <th>Actual results</th>
        <th>Pass / Fail</th>
    </tr>
    <tr>
        <td>2</td>
        <td>Create User</td>
        <td>Logged in as Chairman account</td>
        <td><ol>
        <li>Nagivate to user management page</li>
        <li>Click on create user</li>
        <li> Insert new user credentials</li>
        <li> Submit form</li>
        <li> User will receive an email with registration information</li>
        <li> User will be requested to pick a password and complete registration</li></ol></td>
        <td>• <strong>Full name</strong>: The full name of the user<br />
            • <strong>Username</strong>: A unique identifier for the user<br />
            • <strong>Email</strong>: The user's email address<br />
            • <strong>Contact Number</strong>: The user's phone number<br />
            • <strong>Department</strong>: Which department the user is part of<br /></td>
        <td>An active user account inside the database</td>
        <td>-</td>
        <td>-</td>
    </tr>
</table>

## Password Strength

<table>
    <tr>
        <th>Test ID</th>
        <th>Test description</th>
        <th>Pre Condition</th>
        <th>Test Steps</th>
        <th>Test Data (inputs)</th>
        <th>Expected Results</th>
        <th>Actual results</th>
        <th>Pass / Fail</th>
    </tr>
    <tr>
        <td>3</td>
        <td>Password doesn't meet required strength</td>
        <td>User account created by the chairman, awaiting password selection through email</td>
        <td><ol>
        <li>User navigates to his email and finds the registration form
        <li>User clicks on the link and gets redirected to complete registration
        <li>User will be displayed a warning line with missing characters / symbols till he meets the password strength requirement
        </ol></td>
        <td>Password, by the user</td>
        <td>User will be shown a red warning as long as the password doesn't contain a mix of upper and lower case characters, numbers and atleast one symbol. Password must be only English Alphabet letters</td>
        <td>-</td>
        <td>-</td>
    </tr>
</table>

## Create Task

<table>
    <tr>
        <th>Test ID</th>
        <th>Test description</th>
        <th>Pre Condition</th>
        <th>Test Steps</th>
        <th>Test Data (inputs)</th>
        <th>Expected Results</th>
        <th>Actual results</th>
        <th>Pass / Fail</th>
    </tr>
    <tr>
        <td>4</td>
        <td>Create task</td>
        <td> User is logged in as a Chairman/Departmant Head</td>
        <td><ol>
        <li>Navigate to Manage Tasks page</li>
        <li>Click on Create Task</li>
        <li>Enter task details</li>
        <li>Click submit Task</li>
        </ol></td>
        <td>
        • <strong>Task name</strong>: The name of the task<br />
            • <strong>Task Description</strong>: A breif description about the task<br />
            • <strong>Assigned User</strong>: The users the tasks are assigned for<br />
            • <strong>Due Date</strong>: The date that the task needs to be completed by<br />
        </td>
        <td>Task is successfully created in the database with the relevant details, assigned users will be notified through their email addresses.</td>
        <td></td>
        <td></td>
    </tr>
</table>

## Upload Files

<table>
    <tr>
        <th>Test ID</th>
        <th>Test description</th>
        <th>Pre Condition</th>
        <th>Test Steps</th>
        <th>Test Data (inputs)</th>
        <th>Expected Results</th>
        <th>Actual results</th>
        <th>Pass / Fail</th>
    </tr>
    <tr>
        <td>5</td>
        <td>Upload Files functionality</td>
        <td>User is logged in</td>
        <td><ol>
        <li>Navigate to the Upload File page</li>
        <li>Click on Upload button</li>
        <li>Select a file from the pop-up window explorer</li>
        <li>Confirm Upload</li>
        </ol></td>
        <td>• <strong>File</strong>: txt, image, pdf, word, powerpoint, excel<br />
            • <strong>File description</strong>:brief description about the uploaded file<br />
            </td>
        <td>File is successfully uploaded and a confirmation message is displayed.</td>
        <td></td>
        <td></td>
    </tr>
</table>

## Manage Task

<table>
    <tr>
        <th>Test ID</th>
        <th>Test description</th>
        <th>Pre Condition</th>
        <th>Test Steps</th>
        <th>Test Data (inputs)</th>
        <th>Expected Results</th>
        <th>Actual results</th>
        <th>Pass / Fail</th>
    </tr>
    <tr>
        <td>6</td>
        <td>Manage information regarding a specific task</td>
        <td>User has found the desired task to manage, entered the details and has sufficient permissions to edit the task</td>
        <td><ol>
            <li>User locates and enters the desired task to edit
            <li>User clicks 'edit task' button
            <li>User changes the required fields of the task and adjusts them according to his needs
            <li>User confirms his changes
        </ol></td>
        <td>Edits the necessary data related to the task: task name, description, location, due date and status</td>
        <td>The new information will be displayed as the task details</td>
        <td>-</td>
        <td>-</td>
    </tr>
</table>

## Search for task

<table>
    <tr>
        <th>Test ID</th>
        <th>Test description</th>
        <th>Pre Condition</th>
        <th>Test Steps</th>
        <th>Test Data (inputs)</th>
        <th>Expected Results</th>
        <th>Actual results</th>
        <th>Pass / Fail</th>
    </tr>
    <tr>
        <td>7</td>
        <td>Search for task within the system</td>
        <td>User must be logged in, search criteria for tasks must be selected</td>
        <td><ol><li>User selected the search criteria to be 'searching for tasks'
        <li>User enters relevant details
        <li>User presses the search button</ol></td>
        <td>Task related details such as task name, description, status, assigned users</td>
        <td>A list of tasks which match the search criteria</td>
        <td>-</td>
        <td>-</td>
    </tr>
</table>

## View Task

<table>
    <tr>
        <th>Test ID</th>
        <th>Test description</th>
        <th>Pre Condition</th>
        <th>Test Steps</th>
        <th>Test Data (inputs)</th>
        <th>Expected Results</th>
        <th>Actual results</th>
        <th>Pass / Fail</th>
    </tr>
    <tr>
        <td>8</td>
        <td>View task information, will display all information related to a specific task</td>
        <td>List of task(s) found after searching</td>
        <td><ol>
        <li> User selects a task and clicks on it
        <li> Information about the selected task will be displayed
        </ol></td>
        <td>-</td>
        <td>Information about the required task will be displayed. If user has the permission, he will be shown an edit button to update the content of the task</td>
        <td></td>
        <td></td>
    </tr>
</table>

## Search for user

<table>
    <tr>
        <th>Test ID</th>
        <th>Test description</th>
        <th>Pre Condition</th>
        <th>Test Steps</th>
        <th>Test Data (inputs)</th>
        <th>Expected Results</th>
        <th>Actual results</th>
        <th>Pass / Fail</th>
    </tr>
    <tr>
        <td>9</td>
        <td>Search for existing user within the system</td>
        <td>User must be logged in, search criteria to be 'searching for users'</td>
        <td><ol><li>User selected the search criteria for searching for users
        <li>User enters relevant details
        <li>User presses the search button</ol></td>
        <td>Searched user related credentials such as name, username, phone number</td>
        <td>A list of users which match the search criteria</td>
        <td>-</td>
        <td>-</td>
    </tr>
</table>


## Contact Users

<table>
    <tr>
        <th>Test ID</th>
        <th>Test description</th>
        <th>Pre Condition</th>
        <th>Test Steps</th>
        <th>Test Data (inputs)</th>
        <th>Expected Results</th>
        <th>Actual results</th>
        <th>Pass / Fail</th>
    </tr>
    <tr>
        <td>10</td>
        <td>Contact User Functionality</td>
        <td>User is logged in , contacted user must exist</td>
        <td><ol>
        <li>Navigate to Contact Users page</li>
        <li>Enter user details</li>
        <li>Enter a message</li>
        <li>Click Send</li>
        </ol></td>
        <td>• <strong>Contacted user info</strong>:username<br />
            • <strong>Message content</strong>:the massage that needed to be sent<br />
            </td>
        <td>Message is successfully sent and a log entry is created in the database.</td>
        <td></td>
        <td></td>
    </tr>
</table>
