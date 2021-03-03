Welcome to the wombatforensics wiki!
--

This wiki will contain documentation related to the development, deployment, and usage of Wombat Forensics. I've got a ways to go to get all the documentation written and posted, but I'll do what I can to get it finished by the v1.0 release.

Latest News
--

Working on the v0.4 release.
During the v0.4 coding, I decided to remove TSK filesystem parsing instead to opt for my own so I can add parsing other filesystems not covered by the sleuthkit. Finished FAT12, FAT16, and FAT32, and EXFAT. Done with EXT2/3/4. I also improved load time of large files by converting the direct block list to an extent model for ext2/3. I may also implement this extent model for the FAT's since the extent model of offset,length;offset,length; is also how i store the "layout" for content in my code. I almost finished implementattion of minimal NTFS for the v0.4 release. I won't have compressed, sparse, encrypted, security information, quota, journal, (all the complex NTFS features) ready for v0.4, but I will continue to implement them and hopefully have most of the parsing ones ready for v0.5.