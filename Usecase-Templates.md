## Login to CRM
<table>
    <tr>
      <th>Name</th>
      <td>
        Login to CRM
      </td>
    </tr>
    <tr>
      <th>Brief Description</th>
      <td>
        This use case outlines the procedure that allows users to access the CRM system by entering their credentials and authenticating themselves.
    </td>
    </tr>
    <tr>
      <th>Actors</th>
      <td>
       Department Head, Chairman, Member
      </td>
    </tr>
    <tr>
      <th>Preconditions</th>
      <td>
        1. The user must have an existing account with credentials set up in the CRM system<br />
        2. The CRM system is operational and accessible.
      </td>
    </tr>
    <tr>
      <th>Basic Flow</th>
      <td>
        1. The user enters their username and password into the designated fields.<br />
        2. The system validates the credentials against the user database.<br />
        3. The user is redirected to the homepage or dashboard of the CRM system.<br />
      </td>
    </tr>
    <tr>
      <th>Alternate Flow</th>
      <td>
        <ul>
            <li>The user selects the "Remember Me" option on the login page.</li>
        <ul>
            <li>The system sets a persistent cookie or token on the user's device.</li>
            <li>On subsequent visits, the system automatically logs in the user without requiring manual entry of credentials.</li>
        </ul>
      </td>
    </tr>
    <tr>
        <th>Exception Flow</th>
        <td>
            <ul>
                <li>If the user forgets their password:
                    <ol>
                        <li>The user clicks on the "Forgot Password" button</li>
                        <li>The user is prompted to enter their email address or username to verify their identity</li>
                        <li>The system sends a password reset link to the user's registered email address</li>
                    </ol>
                </li>
                <li>If the user enters incorrect login credentials:</li>
                <ol>
                    <li>The system displays an error message indicating that the username or password is incorrect.</li>
                    <li>The user is prompted to re-enter the login credentials.</li>
                </ol>
            </ul>
        </td>
    </tr>
      <th>Post Conditions</th>
      <td>
        The user has gained access to the CRM system and can use its features according to their privileges
      </td>
    </tr>
</table>

## Manage Users
<table>
    <tr>
      <th>Name</th>
      <td>
        Manage Users
      </td>
    </tr>
    <tr>
      <th>Brief Description</th>
      <td>
        This use case involves managing user accounts within the CRM system, encompassing the creation of new user accounts, deletion of existing accounts, and updating the privileges of current users.
    </td>
    </tr>
    <tr>
      <th>Actors</th>
      <td>
        Chairman
      </td>
    </tr>
    <tr>
      <th>Preconditions</th>
      <td>
        The actor must be logged into the system with the necessary privileges to manage (add, remove, or update) user accounts
      </td>
    </tr>
    <tr>
      <th>Basic Flow</th>
      <td>
      <ol>
        <li> Access User Management: The privileged user accesses the user management section of the CRM system.</li>
        <li> Select Action: The system presents options to either add a new user, delete an existing user, or update the privileges of an existing user.</li>
        <li> Perform Action:</li>
        <ul>
            <li> For Adding a User:</li>
            <ol>
                <li>Enter details for the new user, such as name, email, role, and initial password.
                <li>Submit the form to create a new account.
                <li>The system validates information and checks for conflicts.
                <li>Upon successful validation, the system creates a new account.
                <li>Confirmation is sent to the privileged user.
            </ol>
            <li> For Deleting a User:</li>
            <ol>
                <li>Select the user to be deleted from a list or search option.</li>
                <li>Confirm the deletion.</li>
                <li>The system deletes the user account.</li>
                <li>Confirmation is sent to the privileged user.</li>
            </ol>
            <li> For Updating User Privileges:</li>
            <ol>
                <li>Select the user whose privileges need updating from a list or search option.</li>
                <li>Update the role or privileges as required.</li>
                <li>Submit the changes.</li>
                <li>The system updates the user account details.</li>
                <li>Confirmation is sent to the privileged user.</li>
            </ol>
        </ul>
        </ol>
      </td>
    </tr>
    <tr>
      <th>Exception Flow</th>
      <td>
        If a conflict arises (e.g., ID already exists during addition) or required information is missing or invalid, the system will display an appropriate error message and prompt the user to correct the input.
      </td>
    </tr>
    <tr>
      <th>Post Conditions</th>
      <td>
        The user account within the CRM system has been successfully managed according to the chosen action
      </td>
    </tr>
</table>

## Contact User
<table>
    <tr>
      <th>Name</th>
      <td>
        Contact User
      </td>
    </tr>
    <tr>
      <th>Brief Description</th>
      <td>
        This use case details how users of the CRM system can contact one another within the system.
    </td>
    </tr>
    <tr>
      <th>Actors</th>
      <td>
        Chairman, Department Head, Member
      </td>
    </tr>
    <tr>
      <th>Preconditions</th>
      <td>
        <ul>
          <li>The user initiating contact is logged into the CRM system.</li>
          <li>The user to be contacted has an account in the CRM system.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <th>Basic Flow</th>
      <td>
        <ol>
          <li>The user navigates to the internal communication section or user directory within the CRM system.</li>
          <li>The user selects the 'Contact User' option or locates the user they wish to contact.</li>
          <li>The system presents an interface to compose a message or choose a method of communication (e.g., email, internal messaging, etc.)</li>
          <li>The recipient user receives a notification that a new message has arrived.</li>
          <li>The communication is logged by the system for record-keeping and auditing purposes.</li>
        </ol>
      </td>
    </tr>
    <tr>
    <tr>
      <th>Exception Flow</th>
      <td>
        <ul>
            <li>If the recipient user is not found in the directory: The system notifies the sender that the user could not be found.</li>
            <li>If there is an issue with the messaging system (e.g., server error, network issue), the system notifies the sender that the message could not be sent.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <th>Post Conditions</th>
      <td>
        The message has been sent to the recipient user, and the sender is informed of the successful delivery.
      </td>
    </tr>
</table>


## Manage Tasks
<table>
    <tr>
        <th>Name</th>
        <td>
            Manage Tasks
        </td>
    </tr>
    <tr>
        <th>Brief Description</th>
        <td>
            This use case outlines the procedures for managing tasks within a system, including the creation of new
            tasks,
            assignment of tasks to team members, and logging of tasks in the database.
        </td>
    </tr>
    <tr>
        <th>Actors</th>
        <td>
            Chairman, Department Head
        </td>
    </tr>
    <tr>
        <th>Preconditions</th>
        <td>
            <li> The actor must be logged into the system with the necessary privileges to manage tasks.</li>
            <li>Team members to whom tasks might be assigned are registered in the system.</li>
        </td>
    </tr>
    <tr>
        <th>Basic Flow</th>
        <td>
            1. The actor accesses the task management section of the system.<br />
            2. The system presents options to either create a new task or assign a task to a team member.<br />
            3. Perform Action:<br />
            <ul>
                <li>For Creating a Task:</li>
                <ol>
                    <li>Enter details for the new task.
                    <li>Submit the form to create the task.
                    <li>The system validates the information and creates a new task.
                    <li>Confirmation is sent to the actor that the task has been created.
                </ol>
                <li>For Assigning a Task:</li>
                <ol>
                    <li>Select a task to be assigned from a list of available tasks.</li>
                    <li>Choose a team member to assign the task to.</li>
                    <li>Submit the assignment.</li>
                    <li>The system updates the task with the assigned team member's details.</li>
                    <li>Confirmation is sent to the actor and assigned team member.</li>
                </ol>
            </ul>
                4. The system displays the search results to the user.<br />
            </ol>
        </td>
    </tr>
    <tr>
        <th>Post Conditions</th>
        <td>
            The task within the system has been successfully managed according to the chosen action (created, assigned).
        </td>
    </tr>
</table>

## View Task
<table>
    <tr>
      <th>Name</th>
      <td>
        View Task
      </td>
    </tr>
    <tr>
      <th>Brief Description</th>
      <td>
        This use case allows users to view details of a specific task within the CRM system, including its status, description, assignees, and any related updates or comments.
    </td>
    </tr>
    <tr>
      <th>Actors</th>
      <td>
        Chairman, Department Head, Member
      </td>
    </tr>
    <tr>
      <th>Preconditions</th>
      <td>
        <ol>
            <li>The user is logged into the CRM system with permissions that allow task viewing.</li>
            <li>The task exists within the CRM system.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <th>Basic Flow</th>
      <td>
        <ol>
            <li>The user navigates to the task management area within the CRM system.</li>
            <li>The user selects or searches for a task to view.</li>
            <li>The system retrieves and displays detailed information about the tasks available to the user, including its current status, assignee(s), description, comments, attachments, due dates, and history of changes.</li>
            <li>The user reviews the task details as needed.</li>
            <li>If the user has the appropriate permissions, they may perform additional actions such as editing, assigning, or closing the task.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <th>Exception Flow</th>
      <td>
        If the task cannot be found the system displays 'No Tasks Available'.
      </td>
    </tr>
    <tr>
      <th>Post Conditions</th>
      <td>
        <ol>
            <li>The user has accessed and viewed the task's information.</li>
            <li>The system logs the user's access to the task details for auditing purposes.</li>
        </ol>
      </td>
    </tr>
</table>

## Upload File
<table>
    <tr>
      <th>Name</th>
      <td>Upload File</td>
    </tr>
    <tr>
      <th>Brief Description</th>
      <td>This use case outlines the steps for users to upload files to a specific task within the CRM system.</td>
    </tr>
    <tr>
      <th>Actors</th>
      <td>Chairman, Department Head, Member</td>
    </tr>
    <tr>
      <th>Preconditions</th>
      <td>The user is logged into the CRM system and is on the relevant task page.<br>The user has permission to upload files to the task.</td>
    </tr>
    <tr>
      <th>Basic Flow</th>
      <td>
        1. The user clicks on the 'Upload File' button or link in the task.<br>
        2. The system displays a file selection dialog box.<br>
        3. The user selects the file(s) they wish to upload.<br>
        4. The user confirms the selection and initiates the upload process.<br>
        5. The system saves the file to the appropriate cloud storage location and updates the task with a reference to the uploaded file.<br>
        6. The system confirms successful upload to the user and displays the file as an attachment in the task.
      </td>
    </tr>
    <tr>
      <th>Alternate Flow</th>
        <td>
            The user can drag and drop the files directly into the designated area for file upload.
        </td>
    </tr>
    <tr>
      <th>Exception Flow</th>
      <td>
        <ul>
            <li>
                If there is an issue with the user's connection or the system during the upload:<br>
                1. The system displays a message that the upload failed.<br>
                2. The user is prompted to try the upload again.
            </li>
            <li>
                If the file type or size does not meet the system's criteria:<br>
                1. The system displays an error message indicating the issue with the file.<br>
                2. The user selects a different file that complies with the requirements and tries to upload again.
            </li>
        </ul>
      </td>
    </tr>
    <tr>
      <th>Post Conditions</th>
      <td>The file has been successfully uploaded to the CRM system and is linked to the appropriate task.</td>
    </tr>
</table>

## Search for Student
<table>
  <tr>
    <th>Name</th>
    <td>Search for Student</td>
  </tr>
  <tr>
    <th>Brief Description</th>
    <td>
      This use case describes the process by which a user can search for student details using their
      name or ID card number within the CRM system.
    </td>
  </tr>
  <tr>
    <th>Actors</th>
    <td>Chairman, Department Head</td>
  </tr>
  <tr>
    <th>Preconditions</th>
    <td>
      <ol>
        <li>The user must be logged into the system with sufficient privileges.</li>
        <li>The student information must exist in the linked database.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <th>Basic Flow</th>
    <td>
      <ol>
        <li>The user selects the option to search for a student.</li>
        <li>The user inputs the student's name or ID card number.</li>
        <li>The system queries the database for the student information.</li>
        <li>The system displays the search results to the user.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <th>Exception Flow</th>
    <td>
      <ol>
        <li>
          If the student does not exist in the database:
          <ul>
            <li>The system displays a message indicating no matching records were found.</li>
          </ul>
        </li>
        <li>
          If the database is unreachable:
          <ul>
            <li>
              The system displays an error message indicating it cannot retrieve the information
              now.
            </li>
          </ul>
        </li>
      </ol>
    </td>
  </tr>
  <tr>
    <th>Post Conditions</th>
    <td>
      The student's information is displayed to the user, or an appropriate message is shown if no
      matches are found or if there is an error.
    </td>
  </tr>
</table>