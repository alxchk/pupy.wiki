# Info:
This is a page for documenting pupy's functionality, as well as what is currently broken. Broken items will have issues opened en masse once the list is compiled, this is purely for convenience on my (Strazzom's) part.

All testing was done on a Windows 7 SP1 x86 physical installation. It was not updated at the time of testing, and was a fresh install.

"Working" is defined as being able to execute successfully and/or retrieve data without errors, (cosmetic errors are OK).

# Functionality:

✓ = working
X = broken
O = not tested

# Launchers:
Functionality | Status
|---|---|
connect | ✓
bind | ✓
auto_proxy | O
dnscnc | O

# Commands:
Functionality | Description | Status
|---|---|
sessions | list/interact with established sessions | ✓
jobs | Manage Jobs | O
help | Show help | ✓
exposed | list exposed objects/methods | O                                 
python | Start the local python interpreter (for debugging purposes) | O  
dnscnc | DNSCNC control | O                                               
tag | Assign tag to current session                                
exit | Exit Shell                                                   
connect | Connect to the bind payload                                  
run | Run a module on one or multiple clients                      
logging | Show/set log level                                           
config | Work with configuration file                                 
gen       Generate payload                                             
restart   Restart pupysh                                               
listen    start/stop/show current listeners                            

{ MODULES }
CATEGORY  NAME               HELP                                                                                                                           
------------------------------------------------------------------------------------------------------------------------------------------------------------
admin     shares             List Local And Remote Shared Folder And Permission                                                                             
admin     getpid             List Process Information                                                                                                       
admin     psh                Load/Execute Powershell Scripts                                                                                                
admin     ssh                Ssh Client                                                                                                                     
admin     rfs                Mount Remote Fs As Fuse Fs To Mountpoint                                                                                       
admin     smbspider          Walk Through A Smb Directory And Recursively Search A String Into Files                                                        
admin     shell_exec         Execute Shell Commands On A Remote System                                                                                      
admin     alive              Request To Send Keepalive Packets On Rpyc Level                                                                                
admin     rdesktop           Start A Remote Desktop Session Using A Browser Websocket Client                                                                
admin     cp                 Copy File Or Directory                                                                                                         
admin     interactive_shell  Open An Interactive Command Shell With A Nice Tty                                                                              
admin     rm                 Remove A File Or A Directory                                                                                                   
admin     smb                Copy Files Via Smb Protocol                                                                                                    
admin     netstat            List Terminal Sessions                                                                                                         
admin     become             Become User                                                                                                                    
admin     last               List Terminal Sessions                                                                                                         
admin     rdp                Enable / Disable Rdp Connection Or Check For Valid Credentials On A Remote Host                                                
admin     w                  List Terminal Sessions                                                                                                         
admin     getdomain          Get Primary Domain Controller                                                                                                  
admin     cd                 Change Directory                                                                                                               
admin     pexec              Execute Shell Commands Non-Interactively On A Remote System In Background Using Popen                                          
admin     ps                 List Processes                                                                                                                 
admin     zip                Zip / Unzip File Or Directory                                                                                                  
admin     mkdir              Create An Empty Directory                                                                                                      
admin     dns                Retrieve Domain Name From Ip And Vice Versa                                                                                    
admin     clear_logs         Clear Event Logs                                                                                                               
admin     psexec             Launch Remote Commands Using Smbexec Or Wmiexec                                                                                
admin     pyexec             Execute Python Code On A Remote System                                                                                         
admin     beroot             Windows Privilege Escalation                                                                                                   
admin     cat                Show Contents Of A File                                                                                                        
admin     pyshell            Open An Interactive Python Shell On The Remote Client                                                                          
admin     mv                 Move File Or Directory                                                                                                         
admin     display            Set Display Variable                                                                                                           
admin     ip                 List Interfaces                                                                                                                
admin     sudo_alias         Write An Alias For Sudo To Retrieve User Password                                                                              
admin     igd                Upnp Igd Client                                                                                                                
admin     http               Trivial Get/Post Requests Via Http Protocol                                                                                    
admin     x509               Fetch Certificate From Server                                                                                                  
admin     getppid            List Parent Process Information                                                                                                
admin     drives             List Valid Drives In The System                                                                                                
admin     date               Get Current Date                                                                                                               
admin     getuid             Get Username                                                                                                                   
admin     pwd                Get Current Working Dir                                                                                                        
admin     ls                 List System Files                                                                                                              
creds     loot_memory        Crawl Processes Memory And Look For Cleartext Credentials                                                                      
creds     creddump           Download The Hives From A Remote Windows System And Dump Creds                                                                 
creds     lazagne            Retrieve Passwords Stored On The Target                                                                                        
creds     mimipy             Run Mimipy To Retrieve Credentials From Memory                                                                                 
creds     creds              Database Containing All Passwords Found                                                                                        
creds     changeme           Default Credential Scanner                                                                                                     
creds     memstrings         Dump Printable Strings From Process Memory For Futher Analysis                                                                 
exploit   mimikatz           Execute Mimikatz From Memory                                                                                                   
exploit   exploit_suggester  Exploit Suggester                                                                                                              
exploit   shellcode_exec     Executes The Supplied Shellcode On A Client                                                                                    
exploit   impersonate        List/Impersonate Process Tokens                                                                                                
gather    keylogger          A Keylogger To Monitor All Keyboards Interaction Including The Clipboard :-)                                                   
gather    hashmon            Try To Find Clear Text Passwords In Memory                                                                                     
gather    get_info           Get Some Informations About One Or Multiple Clients                                                                            
gather    contacts           To Get Contacts                                                                                                                
gather    search             Walk Through A Directory And Recursively Search A String Into Files                                                            
gather    check_vm           Check If Running On Virtual Machine                                                                                            
gather    outlook            Interact With Outlook Session Of The Targeted User                                                                             
gather    record_mic         Record Sound With The Microphone !                                                                                             
gather    pywerview          Rewriting Of Some Powerview'S Functionalities In Python                                                                        
gather    apps               To Interact Manage Applications                                                                                                
gather    call               To Get Call Details                                                                                                            
gather    gpstracker         To Interact With Gps                                                                                                           
gather    mouselogger        Log Mouse Clicks And Take Screenshots Of Areas Around It                                                                       
gather    powerview          Execute Powerview Commands                                                                                                     
gather    get_hwuuid         Try To Get Uuid (Dmi) Or Machine-Id (Dbus/Linux)                                                                               
gather    webcamsnap         Take A Webcam Snap :)                                                                                                          
gather    usniper            Globally Capture String Or Register During Execution At Specified                                                              
gather    cloudinfo          Retrieve Ec2/Digitalocean Metadata                                                                                             
gather    users              Get Interactive Users                                                                                                          
gather    screenshot         Take A Screenshot :)                                                                                                           
gather    ttyrec             Globally Capture Intput/Output To Tty. Compatible With Kernels                                                                 
general   exit               Exit The Client On The Other Side                                                                                              
general   process_kill       Kill A Process                                                                                                                 
manage    edit               Edit Remote File Locally (Download->Edit->Upload)                                                                              
manage    upload             Upload A File/Directory To A Remote System                                                                                     
manage    hide_process       Edit Current Process Argv & Env Not To Look Suspicious                                                                         
manage    download           Download A File/Directory From A Remote System                                                                                 
manage    getprivs           Manage Current Process Privileges                                                                                              
manage    tasks              Get Info About Registered Background Tasks                                                                                     
manage    memory_exec        Execute A Executable From Memory                                                                                               
manage    lock_screen        Lock The Session                                                                                                               
manage    duplicate          Duplicate The Current Pupy Payload By Executing It From Memory                                                                 
manage    load_package       Load A Python Package Onto A Remote Client. Packages Files Must Be Placed In One Of The Pupy/Packages/<Os>/<Arch>/ Repository  
manage    migrate            Migrate Pupy Into Another Process Using Reflective Dll Injection                                                               
manage    persistence        Enables Persistence Via Registry Keys                                                                                          
network   port_scan          Run A Tcp Port Scan                                                                                                            
network   forward            Local/Remote Port Forwarding And Socks Proxy                                                                                   
network   tcpdump            Module To Reproduce Some Of The Classic Tcpdump Tool Functions                                                                 
privesc   getsystem          Try To Get Nt Authority System Privileges                                                                                      
privesc   bypassuac          Try To Bypass Uac                                                                                                              
privesc   inveigh            Execute Inveigh Commands                                                                                                       
privesc   privesc_checker    Linux Privilege Escalation Scripts                                                                                             
troll     text_to_speach     Use Android Text To Speach To Say Something :)                                                                                 
troll     vibrate            Activate The Phone/Tablet Vibrator :)                                                                                          
troll     msgbox             Pop Up A Custom Message Box                                                                                                    

{ ALIASES }
ALIAS    COMMAND            
----------------------------
info     get_info           
pyexec   pyexec             
exec     shell_exec         
ps       ps                 
migrate  migrate            
shell    interactive_shell  
kill     process_kill       
mount    drives             
du       download -S