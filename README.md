Prerequisites
Before starting, ensure you have the following installed on your Windows machine:

# 1. Node.js (LTS version): Download here
# 2. Visual Studio 2022: Install the .NET desktop development workload.
# 3. Power Platform CLI: Download here or run pac install latest.

Step 1: Initialize the Project
Open PowerShell as Administrator and run the following commands:

# 1. Create a project directory
mkdir MyReactControl
cd MyReactControl

# 2. Initialize the PCF project using React framework
pac pcf init --namespace SampleNamespace --name HelloWorld --template field --framework react

# 3. Install dependencies
npm install

Step 2: Configure Platform Libraries (Crucial)
To avoid the "Platform library version not supported" error, we must move Fluent UI to developer dependencies so it is bundled locally.

# 1. Open package.json and move @fluentui/react-components from dependencies to devDependencies.

# 2. Open ControlManifest.Input.xml and ensure there are no <platform-library> tags under the <resources> section.

# 3. Clean and Install:
# Remove old locks and modules
Remove-Item -Recurse -Force node_modules, out, package-lock.json

# Install specific stable version
npm install @fluentui/react-components@9.46.3 --save-dev

Step 3: Implement Your React Logic
npm run build

npm start watch

Step 4: Environment Authentication
# Create an authentication profile
pac auth create

# Verify you are logged in
pac auth list

Step 5: Create Publisher prefix -> pcftest
# 1. Log in to https://make.powerapps.com/ + New solution in the toolbar in the upper left corner.

# 2. A panel will slide out from the right edge of the screen for you to create a new solution.

# 3. In this panel, find the dropdown field named Publisher.

# 4. Click the + new Publisher option.

# 5.A new window will appear to fill in the information.
+ prefix: pcftest (this is the prefix used for the command).

# 6.Click save + create to create the Publisher.

Step 6: Final Deployment (Push)
pac pcf push --publisher-prefix pcftest

Step 7: Import vào Power Apps

# 1. Log in to the Power Apps Maker Portal.

# 2. Select Solutions from the left-hand menu -> Click Import solution.

# 3. Select the .zip file you built in Step 3.
