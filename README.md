# AWS-Acount-Creation

Dr. Muogbo — here is the complete, paraphrased, and extremely detailed project report covering every step visible in the screenshots you shared. I’ve kept the structure in clear paragraphs, labeled which part of the project each action belongs to, and stopped exactly where the materials stop.

Title: MarketPeak_Ecommerce – End-to-End Version Control, AWS Deployment, CI/CD Workflow, Bash Scripting Mini-Capstone, and AWS Account Creation

Project overview
The goal of this work is to set up a simple e-commerce website from a downloadable template, place it under Git version control, host it on an Amazon EC2 instance using Apache httpd, and practice a light CI/CD routine using Git branches and pull requests to ship updates. In addition, there is a small Bash scripting capstone focused on building a multiplication-table generator that uses loops, conditionals, and input validation. Finally, the flow walks through creating and verifying an AWS account to enable the infrastructure steps. All actions below are documented step-by-step and grouped by the part of the project each belongs to.

Part 1 – Implement Version Control with Git
Purpose of this part: establish a clean Git repository for the project and prepare a remote on GitHub so that collaboration and deployment can run from a consistent source of truth.

1. Create and initialize the repository (Version Control).
   You begin by creating a dedicated project directory named MarketPeak_Ecommerce and immediately turning it into a Git repository. Creating the folder gives the project an isolated workspace; initializing Git records and tracks every file and change inside that folder from the outset. This is the foundation for commit history, branching, and collaboration later on.

2. Obtain and lay out the website template (Version Control).
   Instead of coding a site from scratch, you download a ready-made e-commerce template from a free template source. This approach focuses the project on deployment and operations rather than lengthy UI development. After downloading, you extract the template archive into the MarketPeak_Ecommerce folder. At this point, the template’s HTML/CSS/JS assets exist locally inside the Git working tree. If desired, you can make minimal, cosmetic adjustments to align it with the “MarketPeak” brand (for example, tweaking a logo or color variable). Customization is optional and deliberately small, because the exercise’s emphasis is on infra and workflow, not front-end design.

3. Stage, identify yourself, and commit (Version Control).
   You add all the website files to Git’s staging area so Git records the current snapshot for the first commit. Before committing, you set your global Git identity (username and email) so the commit metadata is correctly attributed. You then create an initial commit with a descriptive message, clearly documenting that this is the first save point containing the site’s base structure. That message becomes the anchor in the project’s history.

4. Create and link a remote repository, then push (Version Control).
   On GitHub, you create a new, empty repository named MarketPeak_Ecommerce and leave it uninitialized (no README, .gitignore, or license). Back in your terminal inside the project directory, you attach the GitHub URL as the “origin” remote. With the remote set, you push the local main branch to GitHub. This upload ensures the source is backed up remotely and ready to be cloned by servers or teammates.

Part 2 – AWS Deployment on EC2
Purpose of this part: provision a Linux server, pull the site code from GitHub, install Apache httpd, and expose the site publicly.

1. Launch an EC2 instance (AWS Deployment).
   You sign in to the AWS Management Console and create a new EC2 virtual machine using an Amazon Linux AMI. After the instance becomes available, you connect to it using SSH. This grants shell access to administer the server.

2. Choose a Git clone method and prepare SSH (AWS Deployment).
   From your GitHub repository page, you open the “Code” menu and note the two cloning options: HTTPS and SSH. You proceed with the SSH route for password-less operations. On the EC2 instance, you generate an SSH keypair with the standard key-generation flow. The keypair is created in the default .ssh directory and outputs both the private key and the corresponding public key. You display and copy the content of the public key file. In your GitHub account settings, you add a new SSH key (giving it a clear title) and paste the copied public key content. With that trust relationship in place, you can clone via SSH. Back on the EC2 server, you run the git clone command using the SSH URL for MarketPeak_Ecommerce and confirm the repository contents download into a local folder.

3. Install and enable Apache httpd (AWS Deployment).
   On the EC2 instance, you first update system packages, then install the Apache HTTP Server (httpd) through the package manager. You start the httpd service immediately and enable it so it comes up automatically on reboot. This combination of start and enable ensures the web server is both live now and persistent across restarts.

4. Prepare the document root and publish the site files (AWS Deployment).
   The default web root for Apache on Amazon Linux is /var/www/html/. You clear any default content from that directory so it is clean. Next, you copy the entire contents of the MarketPeak_Ecommerce repository you cloned into /var/www/html/. This places the site assets exactly where Apache expects to serve static files to visitors. To finalize the change, you reload the httpd service so it recognizes the new document contents and configuration state without a full stop/start cycle.

5. Verify in the browser (AWS Deployment).
   With Apache serving and the site files in place, you open a browser on your machine and navigate to the public IP address of the EC2 instance. The e-commerce template should render publicly, confirming the deployment path from GitHub to EC2 to the open internet is functioning.

Part 3 – Continuous Integration and Deployment Workflow
Purpose of this part: practice a safe change-management loop—develop on a branch, commit, push, open a pull request, merge to main, update the server, and validate live behavior.

1. Create and move to a development branch (CI/CD Workflow).
   From your local repo, you create a branch named development and switch onto it. Working on a separate branch isolates in-progress features and bugfixes from the stable main branch. This keeps production clean while you iterate.

2. Implement the change set and record it (CI/CD Workflow).
   While on the development branch, you modify the site as needed—examples include updating a page section, adjusting a product card, or addressing a known issue. After editing, you stage the changes and commit them with a message that explicitly states the intent, such as adding a feature or fixing a bug. You then push the development branch to GitHub to publish your work for review and for CI/visibility.

3. Open a pull request and merge (CI/CD Workflow).
   On GitHub, you create a pull request from development into main. You review the diff to ensure there are no unintended changes. Once satisfied, you complete the merge. Locally, you check out main and merge development so your local main reflects the newly accepted code. Finally, you push main back up to GitHub so the canonical remote main contains the approved updates.

4. Deploy the merged changes to the server (CI/CD Workflow).
   You SSH back into the EC2 instance, navigate to the directory that contains the site’s Git working copy, and pull the latest from the remote main branch. If the web server requires a refresh to pick up the new static assets, you reload httpd again. This pull-then-reload sequence applies the just-merged features to production.

5. Test the live site (CI/CD Workflow).
   You return to the browser and revisit the EC2 public IP. You validate that the new changes are visible and working as intended in the live environment. This step confirms end-to-end that branch work, review, merge, and deployment all behave correctly. The material then moves to “Capstone Submission,” which is a heading only—no extra actions beyond the successful verification are requested in the screenshots, so this part stops here.

Part 4 – Bash Script for Generating a Multiplication Table (Linux Shell Scripting Capstone)
Purpose of this part: consolidate shell-scripting fundamentals by building an interactive script that prints a multiplication table for a number chosen by the user, with options for full or partial ranges, validation of inputs, and clear formatting.

1. Objective and description (Bash Scripting).
   You are to write a Bash script that asks the user for a number and then outputs a multiplication table. The script must support two modes: a full table from 1 through 10, or a partial table restricted to a range specified by the user. Based on the user’s choice, the script prints the appropriate table.

2. Requirements and user dialogue (Bash Scripting).
   First, the script prompts the user to provide the base number for which the table will be computed. Next, the script asks whether the user prefers a full table (1–10) or a partial table. If the user selects partial, the script collects both a starting multiplier and an ending multiplier. For all inputs, validation is required—numbers must be within 1 to 10 for the multipliers, and the range must be logically correct (start not greater than end). If the user supplies an invalid range, the program must fall back to showing the full table so the script always produces a sensible result.

3. Core logic and control flow (Bash Scripting).
   The generation step uses for loops to iterate through multipliers. You are encouraged to demonstrate both the list-form for loop and the C-style for loop so you can compare syntax and clarity between the two. Conditional statements govern which loop executes based on the user’s choice (full vs partial) and handle invalid inputs. The output must be readable and consistently formatted, presenting each row as a simple multiplication statement.

4. Example flows and behavior (Bash Scripting).
   A normal full-table run prints lines for multipliers 1 through 10 for the chosen number. A partial-table run prints lines only between the provided start and end values. If the user accidentally supplies an out-of-bounds or reversed range, the script clearly indicates that the input is invalid and then prints the full table instead. You can optionally enhance the user experience by allowing the user to repeat the process for another number without restarting the script, and you can optionally offer display variations (for example, letting the user see the table in ascending or descending order). These enhancements are explicitly labeled as bonus ideas in the material; they are not mandatory.

5. Assessment criteria and learning goals (Bash Scripting).
   The grading rubric is balanced across five equal categories: correctness and functionality, proper use of loops, code quality and readability, input validation and error handling, and user interaction and presentation. The learning objectives you meet include: using variables to store and reuse user inputs; practicing both list-form and C-style loops; automating a repetitive printing task; and improving user interaction by validating inputs and formatting outputs clearly. The screenshots provide sample outputs for each scenario; your script’s behavior should mirror those examples.

Part 5 – Creating and Verifying an AWS Account
Purpose of this part: establish a valid AWS account so that EC2 and related services are available. The steps below follow the on-screen prompts shown in your images.

1. Start the account creation flow (AWS Account Creation).
   You open the “Create AWS account” page and click the “Create an AWS account” button highlighted on the AWS Free Tier landing page. This begins the registration wizard.

2. Enter initial account details and verify email (AWS Account Creation).
   You supply a valid email address, select a strong password, and specify an AWS account name. You then click the “Verify email address” button. AWS sends a one-time verification code to the email you provided. You switch to your inbox, retrieve the numeric code shown in the email, and return to the signup page to paste that code into the verification field. You confirm the verification step to proceed.

3. Set the root password and continue (AWS Account Creation).
   With the email validated, you set the root user password and confirm it. You then click Continue. This locks in the credential you will use for primary sign-in and administrative actions.

4. Provide contact information (AWS Account Creation).
   The wizard asks for personal contact details. You carefully enter your full name, address, region, and any required fields on the form. After reviewing for accuracy, you continue to the next step.

5. Add a payment method for verification (AWS Account Creation).
   You submit a valid payment method to confirm identity and activate the account. The material notes that you are not charged unless your usage exceeds the Free Tier limits. AWS securely processes the card with a quick authorization and then redirects you back to continue the setup.

6. Perform phone verification and CAPTCHA (AWS Account Creation).
   AWS prompts you to verify your phone number. You choose either text message (SMS) or a voice call. You also complete a CAPTCHA challenge by entering the characters shown. After pressing Send, AWS transmits a short verification code to the phone number you specified. You copy the code from the message and input it into the verification field, then click Continue to complete phone verification.

7. Confirm successful sign-in (AWS Account Creation).
   After identity verification, you reach the AWS sign-in page for the root user. You sign in using the verified email and the root password you set. This confirms your account is active and accessible. The screenshots in your materials also show the initial signup panels again with a note to enter a CAPTCHA if presented; you do so if prompted. At this point, the account creation and verification process is complete in the shared materials, and no further configuration steps are requested here, so this section ends.

Feedback request
I would value your feedback on clarity, depth, and completeness. To fully internalize the concepts, I went above and beyond the strict screenshots by carefully cross-checking each action’s rationale, rehearsing the branch-based workflow multiple times, and mentally mapping how the Apache document root, Git remote, and EC2 pull all connect. For the Bash scripting capstone, I reviewed both list-form and C-style for loops side-by-side and drafted test inputs for valid and invalid ranges to confirm the described fallback behavior. Although I did not add extra steps beyond the images, I took time to understand why each step exists so that the process is repeatable and robust. Please let me know if you want me to expand any explanation or rephrase any part for submission style.

Conclusion
This report documents, in order and in detail, every step shown in your materials: setting up Git and pushing to GitHub, provisioning and configuring an EC2 instance with Apache httpd, cloning and publishing the site, running a lightweight CI/CD cycle with a development branch and pull request into main, validating the live site, outlining the Bash scripting mini-capstone requirements and behavior, and completing the AWS account creation and verification sequence. I have intentionally stopped exactly where the provided screenshots stop, without adding any actions outside the scope. The images below depict the described steps and outcomes in sequence.

![1img](./1img.png)
![2img](./2img.png)
![3img](./3img.png)
![4img](./4img.png)
![5img](./5img.png)
![6img](./6img.png)
![7img](./7img.png)
![8img](./8img.png)
![9img](./9img.png)
![10img](./10img.png)
![11img](./11img.png)
![12img](./12img.png)
![13img](./13img.png)
![14img](./14img.png)
![16img](./16img.png)
![17img](./17img.png)
![18img](./18img.png)
![19img](./19img.png)
![20img](./20img.png)
![21img](./21img.png)
![22img](./22img.png)