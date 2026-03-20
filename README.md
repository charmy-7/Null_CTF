# Null_CTF
Challenge 1: The Broken Handshake 
"We intercepted a file being sent to a remote server, but the transmission was cut short, corrupting the file's 'DNA'. Our scanners show it should be a ZIP archive, but it won't open. Repair the headers and see what they were trying to hide."

Challenge 2: The Ghost in the Partition 
"The syndicate thought they were clever by deleting their tracks. We found a raw binary dump of a small flash drive. Even though the files look gone, the data never truly leaves the disk. Carve the 'ghost' data out."

Challenge 3: The Chameleon File 
"A suspicious PDF was found on the lead developer's desktop. It opens fine as a document, but the file size is unusually large for just a few pages of text. It's a 'Polyglot'—a file with two identities. Find the second one."

Challenge 4: The Sabotaged Router
"We've recovered a firmware dump from a compromised edge router. The attackers tried to zero out the filesystem signatures to prevent us from mounting it. Identify the SquashFS partition, fix the magic bytes, and find the backdoor credentials."

Challenge 5: The XOR Vault 
"The syndicate used a custom Python script to lock down their sensitive LVM volumes. We found the script, but the key is missing. You'll need to reverse the XOR logic to unlock the container and then navigate the Logical Volume Manager (LVM) to find the flag."

Challenge 6: The Volatile Memory 
"The suspect's laptop was seized while it was still running. We took a full RAM dump (.raw). We believe the flag was never saved to the hard drive and exists only in the environment variables of a hidden process. Use Volatility to pull it from the 'void'."

Challenge 7: The Journal's Secret 
"A critical file was deleted from an Ext4 partition just seconds before the raid. Standard recovery tools are failing because the blocks were partially overwritten. Your only hope is the Ext4 Journal (JBD2). Look into the 'diary' of the filesystem to see what was there."

Challenge 8: The Deep Sea Protocol
"This is it—the Syndicate's master backup. It’s a 4GB monster that looks like a corrupted DVD. We suspect they used 'Deep Sea' steganography. There is a hidden partition at the very end of the disk, and inside that partition is a video. The flag isn't in the video frames... it's hidden in the digital metadata 'DNA' of the stream itself."
