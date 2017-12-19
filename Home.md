Welcome to the ethereum-mining-getting-started wiki!

Here is quick guide how to start mining ETH.

(1)Create Eth address at 
https://www.myetherwallet.com/
Keep the private and public key properly.

(2)download claymore miner here.
Latest is 10.2. Direct  claymore download link. https://mega.nz/#F!O4YA2JgD!n2b4iSHQDruEsYUvTQP5_w
If you need to read more information on Claymore  usage it is https://bitcointalk.org/index.php?topic=1433925.0 


(3) You have to ensure graphic card(s)  are properly installed in the system displaying correct driver in device manager or Linux ( shown in terminal or system setting ) 

(4)After downloading claymore , unzip  the claymore folder (windows or Linux)  and run the batch file in same folder.
The example batch file (for window is here) , Replace the address with your new address created. 


Windows:
Create a batch file with following .Replace blue with your Eth address created at step 1 , Red with your name that you want to name . 
setx GPU_FORCE_64BIT_PTR 0
setx GPU_MAX_HEAP_SIZE 100
setx GPU_USE_SYNC_OBJECTS 1
setx GPU_MAX_ALLOC_PERCENT 100
setx GPU_SINGLE_ALLOC_PERCENT 100
EthDcrMiner64.exe -epool asia1.ethermine.org:4444 -ewal YourEtherWalletaddress.SomeRigname -epsw x
(5)
After running  for 10 mins, you should see your status in mining pool web.
https://ethermine.org/miners/youraddress

We are doing pool mining for your info so the rewards are shared among all the miners.It is preferred to join mining pool than finding a block your own.

(6)Linux AMD GPU driver installation
http://support.amd.com/en-us/kb-articles/Pages/AMDGPU-PRO-Install.aspx




