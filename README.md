# EX.NO – 1: Creating a Private Blockchain

## Aim

To create a Private Blockchain, add nodes, create accounts, and transfer Ether by creating and deploying a Smart Contract.

## Requirements

- Geth (Go Ethereum)
- Visual Studio Code
- Remix IDE
- Windows Command Prompt / VS Code Terminal
- Internet Connection

---

## Procedure

### Step 1: Install Geth

1. Visit [Geth Official Website](https://geth.ethereum.org/) and download the software for Windows.
2. During installation, select both:
   - Geth
   - Development Tools
3. Open Command Prompt and verify the installation:

```bash
geth
```

### Step 2: Create the Blockchain Directory

Create a directory named `go-ethereum` and navigate into it.

```bash
mkdir go-ethereum
cd go-ethereum
```

### Step 3: Create Two Nodes

Create two directories inside `go-ethereum` to represent the blockchain nodes.

```bash
mkdir node1
mkdir node2
```

Open the project directory in Visual Studio Code:

```bash
code .
```

### Step 4: Create Accounts for the Nodes

**For Node 1:**

Open the VS Code terminal and navigate to `node1`.

```bash
cd node1
geth --datadir "./data" account new
```

- Enter and confirm a password.
- Save the generated public address and password in `info.txt`.

**For Node 2:**

Navigate to `node2` and repeat the process.

```bash
cd ..
cd node2
geth --datadir "./data" account new
```

- Enter and confirm a password.
- Save the generated public address and password in `info.txt`.

### Step 5: Create the Genesis Block

1. Navigate to the root `go-ethereum` directory.
2. Create a JSON file named `privateblock.json`.
3. Configure the genesis block using the following details:

- Replace `{CHAIN_ID}` with your chosen Chain ID.
- Verify Chain ID availability using [Chainlist](https://chainlist.org/).
- Replace the initial signer address with the Node 1 address.
- Add the Node 1 and Node 2 addresses as the initial accounts.
- Set the initial balance of both accounts to:

```text
3000000000000000000
```

This represents 3 Ether in Wei.

### Step 6: Initialize Both Nodes

Initialize Node 1 using the genesis block.

```bash
cd node1
geth --datadir ./data init ../privateblock.json
```

Initialize Node 2 using the same genesis block.

```bash
cd ..
cd node2
geth --datadir ./data init ../privateblock.json
```

Both nodes must use the same genesis configuration.

### Step 7: Create a Bootnode

Return to the root directory and create a directory named `bnode`.

```bash
cd ..
mkdir bnode
cd bnode
```

Generate the bootnode key:

```bash
bootnode -genkey boot.key
```

Start the bootnode:

```bash
bootnode -nodekey boot.key -verbosity 7 -addr "127.0.0.1:30301"
```

Save the generated `enode` URL in `info.txt`.

### Step 8: Start Node 1 and Node 2

Create a `password.txt` file inside both `node1` and `node2` directories.

Enter the respective account passwords into these files.

**Start Node 1:**

Navigate to the Node 1 directory and execute:

```bash
geth --datadir "./data" --port 30304 --bootnodes "enode://YOUR_VALUE" --authrpc.port 8547 --ipcdisable --allow-insecure-unlock --http --http.corsdomain="https://remix.ethereum.org" --http.api web3,eth,debug,personal,net --networkid YOUR_NETWORK_ID --unlock YOUR_NODE1_ADDRESS --password password.txt --mine --miner.etherbase=YOUR_SIGNER_ADDRESS
```

**Start Node 2:**

Navigate to the Node 2 directory and execute:

```bash
geth --datadir "./data" --port 30306 --bootnodes "enode://YOUR_VALUE" --authrpc.port 8546 --networkid YOUR_NETWORK_ID --unlock YOUR_NODE2_ADDRESS --password password.txt
```


### Step 9: Connect Remix IDE

1. Visit [Remix IDE](https://remix.ethereum.org/).
2. Open the **Deploy & Run Transactions** tab from the left panel.
3. Change the Environment to **Custom - External HTTP Provider**.
4. Connect to the Node 1 HTTP RPC endpoint:

```text
http://127.0.0.1:8545
```

5. Create a new Solidity file under the Contracts directory named:

```text
New.sol
```

### Step 10: Create and Deploy the Smart Contract

1. Write the Solidity smart contract in `New.sol`.
2. Save the file.
3. Compile the smart contract using the Solidity Compiler.
4. Navigate to the Deploy & Run Transactions tab.
5. Select the compiled contract.
6. Click **Deploy**.

The deployment transaction will be submitted to the private blockchain through Node 1.

---

## Output

### 0. Config File
<img width="1299" height="731" alt="img473" src="https://github.com/user-attachments/assets/97c5e992-a69a-4201-807f-6011f7ed94f0" />

### 1. Starting Node 1
<img width="1299" height="731" alt="img474" src="https://github.com/user-attachments/assets/99350144-8ff0-404e-b5e7-3e480fc626bd" />



### 2. Starting Node 2
<img width="1299" height="731" alt="img490" src="https://github.com/user-attachments/assets/4070be7c-f85f-4245-be92-1565b1e11636" />



### 3. Smart Contract – New.sol
<img width="1308" height="735" alt="img495" src="https://github.com/user-attachments/assets/b530ef8c-7b05-47fd-b064-a4cd99f3e5cf" />



### 4. Deploying Transaction in Remix IDE

<img width="1308" height="735" alt="img519" src="https://github.com/user-attachments/assets/cb069d18-46be-43e5-8a48-48bc9e53a233" />



### 5. Contract Creation Output in Command Prompt
<img width="1308" height="735" alt="img547" src="https://github.com/user-attachments/assets/ee3b241b-8132-44f8-a1ea-72b47ec8e196" />
<img width="1308" height="735" alt="img548" src="https://github.com/user-attachments/assets/b7dde8e8-858c-43d5-8bf4-752db682d066" />



---

## Result

Thus, a Private Blockchain was successfully created using Geth. Two nodes were added, accounts were generated, and a Smart Contract was created and deployed using Remix IDE.
