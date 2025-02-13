## Step 1: Cloning the Repository
Open your terminal and run the following command:
```bash
git clone https://github.com/team-commitment-issues/team_commitment_issues-SOEN341_Project_W25.git
```

## Step 2: Installing MongoDB
### Step 2.1: Installing Community Edition
To use the database for the application, you will need to install MongoDB. For Windows user:
1. Download the MongoDB installer from the [official MongoDB website](https://www.mongodb.com/try/download/community).
2. Run the installer and follow the installation instructions.
3. After the installation, start the MongoDB server by running:
```
C:\Program Files\MongoDB\Server\5.0\bin\mongod.exe
```
**Note:** Adjust the path with your MongoDB location.

### Step 2.2: Installing MongoDB Shell
1. Download the installer from the [official MongoDB website](https://www.mongodb.com/try/download/shell).
2. Run the installer and follow the installation instructions.

## Step 3: Navigate to the Project Directory
```bash
cd team_commitment_issues-SOEN341_Project_W25
```

## Step 4: Setting Up the Backend
Navigate to the backend directory:
```bash
cd backend
```

### Step 4.1: Installing Backend Dependencies
```bash
npm install
```

### Step 4.2: Setting Up Environment Variables
Create a `.env` file in the `backend` directory and copy the following into the file:
```properties
PORT=5000
MONGO_URI=mongodb://localhost:27017/chathavendb
JWT_SECRET=
NODE_ENV=development
```
Create a `.env.test` file in the `backend` directory and copy the following into the file:
```properties
MONGO_URI=mongodb://localhost:27017/testdb
JWT_SECRET=
NODE_ENV=test
```

#### Step 4.2.1: Creating JWT_SECRETs
Open git bash and run the following command:
```bash
$ openssl
```
Then, to generate the key:
```bash
OpenSSL> rand -base64 64
```
Create two distinct keys and assign each one to a JWT_SECRET in their respective `.env` files. Make sure to leave no space between `JWT_SECRET=` and your key.

**IMPORTANT: Both `.env` files should already be ignored in the `.gitignore`. Make sure to **never** push those files to Github!**

## Step 5: Setting Up the Frontend
Navigate to the frontend directory:
```bash
cd ../frontend
```

### Step 5.1: Installing Frontend Dependencies
Run:
```bash
npm install
```

## Step 6: Running the Application