# Challenge 1 - I Guess Bro
## Description
- Bro said “trust me” and sent an image that won't open. Something seems to be off with the chunks, can you fix it?
- I am given a corrupted png here that i have to fix to get the flag.

## Flag
- nite{nutr3la_d1ed_f0r_th1s}

## Solve
- I first made a copy of the image named temp.png to keep the original safe in case something was to happen while solving. i used the basic commands on the png, file, binwalk, exiftool and xxd. after xxd, i saw that the magic bytes of the image were wrong. then i read the description of the challenge which said something about chunks being off. i had no idea at this point what these chunks are or what they mean. so i started researching. whatever i learned during my research is in the "New Concepts" section. so after my research, i opened the file in ghex. i first fixed the magic bytes from 89 70 6E 67 to 89 50 4E 47. then after learning about chunks and chunk headers, i looked for the IHDR, IEND, IDAT and PLTE headers as i saw they were the "critical chunks". i found that IHDR, IEND, IDAT were written as ihdr, iend, idat so i fixed that however i could not find PLTE. so i looked around more and found that it is optional when the color type is 2 or 6 and is not present when it is 0 or 4. so i found in the IHDR chunk at offset 0x19 that the color type is 2 so i ignored the PLTE chunk and saved the image. i then opened it and the image opened where i got the flag.

## New Concepts
- How do pngs work
- What is lossless compression
- What are huffman codes, filtering, different types of filters ( SUB, UP, PAETH, AVG, NONE), LZSS 
- what is redundancy and how its exploited in lossless compression
- How pngs differ from JPEGs
- what are chunks in pngs
- the inital structure of pngs
- the structure of chunks
- what are critical and ancillary chunks
- use of IHDR ( describes image dimensions, color type, bit depth, etc.) 
- use of PLTE ( contains the color palette of the image)
- use of IDAT ( contains the image data )
- use of IEND ( marks the end of the image)

## Tangents
- no tangents as such, the challenge was pretty straight forward





# Challenge 2 - Locked Paradise

## Description
- A client lost access to his system "due to an unknown error". He's supposedly a popular "environmental" activist whose go-to apps are browsers, password managers etc. Dig into the memory dump and recover his important stuff.
- I am given a zip file which contained a Windows 7 memory dump and i have to extract 3 flags.

## Flag
- Flag 1 - flag{w3lc0m3_T0_$T4g3_!_Of_L4B_2}
- Flag 2 - flag{w0w_th1s_1s_Th3_SeC0nD_ST4g3_!!}
- Flag 3 - flag{oK_So_Now_St4g3_3_is_DoNE!!}



## Solve
- i started with unzipping the zip file, aNewWorld.7z . this zip file contained only a memory dump called memdump.raw . I first used windows.info to look for the windows version which was windows 7. i then used pslist to look at the processes which were runninng. since i am not familiar with all the default windows processes, i looked them up one by one to see which are the defaults and which are suspicious. i noticed a keepass.exe. so i used windows.cmdline to look at what the command line had. i noticed keepass.exe was executed with some Hidden.kdbx as its argument. i looked up what is keepass and .kdbx and got to know its some sort of a password management thing and Hidden was the file which stored the passwords. i used windows.filescan to locate Hidden.kdbx and KeePass.exe and extract them. i googled major vulnerabilites regarding KeePass.exe and got to know something about "CVE-2023-32784". it was regarding some master password recovery from memory. i also learnt that it was in versions prior to version 2.54 so i used exiftool on keepass and got to know that the file is in version 2.43 which meant the vulnerability was still there. i researched how to exploit it. i used something called python PoC which is used to find the master password from the memory and it returns the entire password with the first character hidden. when i ran it, it only gave me a 2 character password and it gave me 3 options for the second character so i was utterly stuck. so i paused this approach for now and went back to analysing the memory dump. i straight up looked for strings inside of the dump with any mentions of a password using strings memdump.raw | grep -i password. the output gave 'file:///C:/Users/Alissa Simpson/Pictures/Password.png' and this was a big clue. i got to know there was a user called Alissa Simpson and there was a picture called Password.png which probably had the password to what i was looking for. so used filescan, and dumped it. after renaming the file to Password.png i opened it and was met with an image which had the password "P4SSw0rd_123". now i got the password but i remembered that i still dont know what keepass is exactly so i did not know where do i enter this password so i had to search it up. i installed keepassxc and passed the command 'keepassxc-cli open copyHidden.kdbx' ( i made a copy of Hidden.kdbx just in case ). i entered the password and was given access to something like a shell. i used ls to look around and saw many folders. the general folder had some garbage, other folders were empty and the last folder, Recycle Bin had 3 files, sample, sample2 and Sabka Baap. i opened this Sabka Baap which gave me a flag. this gave me flag 2 so i was confused i thought this would be flag 1. then i went back to read the readme file and i noticed in the line where it says the user was an enviornmental activist, the word enviormnetal was emphasised so i knew that had to be a clue, preferably for flag 1. so i just googled windows enviormnent and the first thing autofill filled was enviornment variables. so i looked up the command to see enviornment variables using volatility 3. i used windows.envars . in the beginning as well as in a lot of places, i saw this random string ZmxhZ3t3M2xjMG0zX1QwXyRUNGczXyFfT2ZfTDRCXzJ9 appearing. after looking at it for a while i realized this is base64 encoding and when i converted it to text, it gave me the first flag. then i went back to windows.cmdline to check for more clues in the command line. i saw that there were many mentions of chrome.exe so i looked up for strings in the memory dump which were links. there i saw a MEGA link. i went there, downloaded the zip file which was uploaded to that link called Important.zip. it had an image inside but i couldnt open/extract it since it was password protected. i used the command line trying to unzip it. i used the unzip command and it said unsupported compression method 99. i checked online and got to know i have to use 7z commands. after that it said "Password is SHA1(stage-3-FLAG) from Lab-1. Password is in lowercase." i tried using the flag from stage-1 but it did not work. i was about to message the mentor regarding this but i saw that just ten minutes prior to me reaching this stage, the mentor had given the password for this stage in the task phase group. i used that to unzip it. i then opened the image inside where i got the third flag.

## New Concepts
- How do pngs work
- What is lossless compression
- What are huffman codes, filtering, different types of filters ( SUB, UP, PAETH, AVG, NONE), LZSS 
- what is redundancy and how its exploited in lossless compression
- How pngs differ from JPEGs
- what are chunks in pngs
- the inital structure of pngs
- the structure of chunks
- what are critical and ancillary chunks
- use of IHDR ( describes image dimensions, color type, bit depth, etc.) 
- use of PLTE ( contains the color palette of the image)
- use of IDAT ( contains the image data )
- use of IEND ( marks the end of the image)

## Tangents
- no tangents as such, the challenge was pretty straight forward




# Challenge 3 - Painter
## Description
- There was a painter working for a security company who attempted to deceive one of the employees.
- Im given a pcap file with some USB traffic captured

## Flag
- nite{r15_th3_fl4g}


## Solve
- i opened the pcap file in wireshark and assumed it was a regular network packet (since it was supposed to be), but all packets contained urb_interrupt in the file and the protocol column listed usb. i knew nothing about it so i began to learn a bit. i learned that this was no network capture, but a network sniffer. a capture of the traffic between a computer and a usb device. i then learned that there are 4 types of usb transfer, isochronous, interrupt, control and bulk. interrupts are small and infrequent; most interrupt devices, such as the keyboard and mouse, use them. that means that someone used a keyboard or moved a mouse. i observed all the packets were of 68-bytes length. i learned that this is the 64 byte header followed by 4 bytes of actual data which is displayed as "leftover capture data" in wireshark. for the first packet it was 0000fd00. a 4 byte report is the standard mouse report format, with byte 0 = buttons, byte  1 = x movement, byte 2 = y movement, byte 3 = scroll wheel. so 00 00 fd 00 was no button pressed, no x movement, 0xfd y movement and no scroll. the movement values are signed bytes, which means that 0xfd = 253 - 256 = -3, which means the mouse moved up 3 units. the values of the movement are relative, so it was necessary for me to calculate the total, and then plot the points of the movement. i exported the data from wireshark as a csv file to get the data out. i then wrote a python program that reads in the csv, converts each hex string to bytes, converts the x and y values to signed numbers, and plots all the points using matplotlib and accumulates the x and y values. i created two graphs: one for all movement, and one for only the points at which the left button was being held down (b[0] & 1) as that would be the only time someone is drawing. i didn't have the package matplotlib installed, so i got it with pip install matplotlib. this is clearly demonstrated in the left-click plot.



- code-
```
import csv
import matplotlib.pyplot as plt

def signed(b):
    return b - 256 if b > 127 else b

x = y = 0
all_pts, click_pts = [], []

with open("mouse.csv", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        h = row["Leftover Capture Data"].strip().replace(":", "")
        if len(h) < 6:
            continue
        b = bytes.fromhex(h)
        x += signed(b[1])
        y += signed(b[2])
        all_pts.append((x, y))
        if b[0] & 1:
            click_pts.append((x, y))

fig, ax = plt.subplots(1, 2, figsize=(14, 5))
for a, pts, title in [(ax[0], all_pts, "All movement"), (ax[1], click_pts, "Left-click held")]:
    if pts:
        xs, ys = zip(*pts)
        a.scatter(xs, ys, s=2)
    a.set_title(title)
    a.invert_yaxis()
    a.set_aspect("equal")
plt.show()
```
## New Concepts 
- what usb is at the protocol level and that usb traffic can be captured just like network traffic
- what a urb (usb request block) is
- the 4 usb transfer types (isochronous, interrupt, control, bulk) and their values in wireshark
- the 64 byte header and what "leftover capture data" is
- the mouse report format (buttons, x, y, wheel)
- relative movement and why the values need to be added up to get the cursor position
- wireshark display filters on usb fields, apply as column, and exporting packet dissections to csv
- reading csv files in python 
- plotting with matplotlib (scatter plots, inverting the y axis, equal aspect ratio)

## Tangents 
- i first thought it was a keyboard capture and was getting ready to decode keystrokes, but then i saw every report was only 4 bytes, which is the mouse format, so i dropped that
- i tried the filter usb.transfer_type==0x2 first and it returned nothing, so i was confused for a while. then i found out 0x2 is control and 0x1 is interrupt, and all the packets were interrupt




# Challenge 4 - RAR Of The Abyss
## Description 
- "Two philosophers peer into the networked abyss and swap a secret. Use the secret to decrypt the Abyss' RAwR and pull your flag from the void."
- i am given a pcap file called abyss which has a lot of network traffic and i have to find the flag hidden somewhere in it. 

## Flag 
- nite{thus_sp0k3_th3_n3tw0rk_f0r3ns1cs_4n4lyst}


## Solve 
- when i opened up the abyss.pcap file in wireshark, the first thing i noticed in the "info" column in wireshark for all of the dns packets is "unknown operation (10) 0x444e [malformed packet]". i noticed that it appeared to be a pattern in this traffic, every 192.168.0.x host was talking to 8.8.8. to verify that it was only noise, i tried the filter udp.port == 53 && !(frame.len == 64 || frame.len == 71), which returned nothing, so that was the pattern of all the dns packets and no packets were hiding anything. i initially thought that the icmp traffic was suspicious, as frame 1 was a ping from 10.0.1.1 to 10.0.2.1 which was on a different subnet to all of the other traffic, but the content of frame 1 was a "pingrequest", and there were many 10.0.1.x to 10.0.2. icmp was noise too. the id would always be the host number minus one, and the size of each request was 53 bytes, while the size of each reply was 51 bytes. these were the two philosophers, and i followed the stream of tcp traffic from 53001 to 53006 between these two hosts on port 80, then read the payloads. camus asks "are you happy?" and nietzsche answers "yes, after reading the latest of my works. camus asks "what is the password?" and nietzsche answers "b3y0ndg00dand3vil. i selected the tcp segment data (286 bytes) field and used export packet bytes to export just the payload as archive.rar, then used the official unrar from rarlab, inputted the password and extracted flag.txt containing the flag.



## New concepts
- what arp, dns, icmp, ssdp and tcp are and what each of them is used for
- how wireshark guesses a protocol from the port number, and why that leads to "malformed packet" errors when the data is not really that protocol
- what noise or decoy traffic is in a ctf, and finding the odd one out by looking for patterns in ips, lengths and fields
- wireshark display filters like udp.port, frame.len, icmp, ssdp and combining them with &&, || and !
- statistics -> conversations and protocol hierarchy in wireshark
- the tcp 3-way handshake and the tcp flags syn, ack, psh, fin (and rst)
- that the actual data in a tcp connection is carried in the psh packets
- using follow tcp/udp stream and switching between stream indexes
- icmp fields like identifier and sequence number, and why wireshark shows seq=1/256 
- exporting only the payload of a packet using export packet bytes
- the difference between rar5 and the newer rar7 compression, and that 7-zip cannot extract it but the official unrar can




## Tangents
- i spent time trying to make sense of the dns packets as if they were real dns, before realizing they were just text sent over port 53
- i was sure the icmp ping from 10.0.1.1 to 10.0.2.1 was the two philosophers because it was frame 1, on a different subnet, and said "no response found". it turned out to be noise as well
- i thought seq=1/256 in the icmp packets might be a hint, but it was just wireshark showing the same number in two byte orders
- when 7z failed with "unsupported method", i first thought either the password or my export of the packet was wrong, when it was actually just the compression method







# Challenge 5 - Residual Haunting
## Description 
- my system was recently compromised. the hacker stole a lot of information but he also deleted a very important file of mine. i have no idea on how to recover it. the only evidence we have, at this point of time is this memory dump. please help me.
- i am given a windows 7 memory dump (memdump.raw) and i have to recover the deleted file to get the flag.


## Flag 
- inctf{1_is_n0t_EQu4l_7o_2_bUt_th1s_d0s3nt_m4ke_s3ns3}

## Solve
- i investigated the memory dump and started with windows.pslist to see what processes were running. since i am still not familiar with all the default windows processes, i went through the ones i didn't recognize one by one like stikynot.exe, dwm.exe and taskeng.exe. turns out all three are default windows 7 programs. i learnt that checking if a process is legit is not just about the name, you have to check the path, the parent process, the session and whether it should be making network connections. then i used windows.cmdline to check the paths. every process was running from where it should be and all the parent-child relationships were normal for windows 7. one thing that stood out was that there were 2 user sessions. session 1 belonged to a user called eminem (dumpit was run from his desktop). session 2 started at 07:29:30, which is 5 seconds after dumpit was started, so someone else logged in while the dump was being taken. stikynot.exe was running only in session 2 and it started 1 second after explorer.exe, which means it auto started because the user had notes open before logging off. so i thought the sticky notes would have the flag. i located the stickynotes.snt file and dumped it. the note said "the clipboard plugin works well but it doesn't give the flag :p". so it was a decoy. i then used windows.envars on stikynot.exe to check if anything was hidden in the environment variables like in the last lab. there was no flag but i found out that the session 2 user was slimshady and the computer name was 2pac. at this point i went back to the readme and noticed it specifically mentioned a deleted file. combined with the challenge name "residual haunting", i figured the flag had to be in some leftover data of a deleted file. i researched how deleted files can be recovered from memory and learnt about ntfs and the mft i used windows.mftscan.mftscan and saved the output to mft.txt. i then grepped it with keywords from the readme like important, secret, flag, private, password, deleted. i got a lot of results:
    - important.txt (record 60583) - the main target
    - important.lnk 
    - secrets.lnk 
    - flag not here.bmp / .lnk - another decoy 
- the offset given by mftscan (0x3bd8ad28) was the offset of the $file_name attribute inside the record and not the start of the record. mft records are 1024 bytes and aligned to 0x400, so the record started at 0x3bd8ac00. i read it using xxd -s 0x3bd8ac00 -l 1024 memdump.raw. the flag was there but it was broken up with a lot of 0d0a bytes in between which are windows newlines. after removing all the \r\n and joining the pieces i got the flag. the file was small enough that its content was stored directly inside the mft record and since windows caches mft records in ram the record was still in memory even after the file was deleted.







## New Concepts
- how to tell if a windows process is legit (path, parent process, session, user, network activity)
- how windows sessions work and how to spot a second user logging in from pslist (new csrss, winlogon, explorer, dwm)
- what NTFS is
- what the MFT is and what an MFT record contains ($STANDARD_INFORMATION, $FILE_NAME, $DATA)
- resident vs non-resident data in NTFS
- what happens to a file when it is deleted in NTFS
- why MFT records show up in memory dumps (windows caches them in RAM)
- volatility3 commands like windows.envars, windows.mftscan.MFTScan, windows.mftscan.ResidentData
- aligning an offset to the start of an MFT record (rounding down to a multiple of 0x400)
- recognizing 0d0a as \r\n in a hexdump

## Tangents
- i spent time checking default processes one by one (StikyNot.exe, dwm.exe, taskeng.exe) thinking one of them was malware, but all of them were legit
- the sticky note was a complete decoy and only told me that the clipboard plugin would not give the flag
- i got confused about what .sqm files were since a lot of them came up when i grepped for "private"
- at one point i used the wrong offset because my copy-pasted output was cut between two lines, and i ended up looking at a Private_65792_00.sqm record instead of Important.txt
- i didn't know at first that the offset from MFTScan pointed to the $FILE_NAME attribute and not the start of the record, so i had to figure out how to get the actual record start
- grepping for inctf directly did not work because of the \r\n bytes in between the characters of the flag
