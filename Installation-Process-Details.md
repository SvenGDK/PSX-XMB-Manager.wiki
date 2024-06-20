### How PS1 games will be installed
1. Creation of a **"PP"** partition with **pfsshell**
2. Adding game ressources (VCDs, icon, cover, background, ...) to the **"PP"** partition using **pfsshell**
3. Modification of the partition header (**"PP"**) with **hdl_dump**

### How PS2 games will be installed
1. Installation of the game with **hdl_dump** & **-hide** option
2. Creation of the same partition as **"PP"** partition using **pfsshell**
3. Modification of the partition header (**"PP"**) with **hdl_dump**
4. Adding game ressources (icon, background, ...) using **pfsshell**

### How PS2 homebrew will be installed
1. Creation of a **"PP"** partition with **pfsshell**
2. Modification of the partition header with **hdl_dump**
3. Adding homebrew ressources (icon, background, ...) using **pfsshell**