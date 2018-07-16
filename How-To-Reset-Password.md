This TSG gives the instruction of how to reset a SONiC switch password.

1. Edit Grub boot menu options
1.1 First you need to get into grub menu options. This menu is displayed right at the beginning of the boot.  You should get something similar to this, but not the exactly the same. 
Choose the choice Start with SONiC-:
  ![image.png](/.attachments/image-e7d3736c-0ab4-4522-ba19-1b1afca7e50b.png)

1.2 Now we attempt to edit grub's boot option. Press "e" to edit the first grub menu option and navigate to kernel line:
 ![image.png](/.attachments/image-97911942-6f08-4fb5-86cf-4a3e6843cb38.png)

1.3 Remove quiet  and add  init=/bin/bash
 ![image.png](/.attachments/image-2e9aa764-7192-4290-a840-bbb55cbf20a4.png)

1.4 Press Ctrl-x to boot

2. Remount / and /proc
2.1 After successfully boot you will be presented with bash command prompt:
 ![image.png](/.attachments/image-1e013663-bcc1-460c-b63f-9d0da916124b.png)

```
mount -o remount,rw / 
mount -o remount,rw /proc
```

3 Reset password
3.1 To reset an actual password is now simple as typing :
`passwd admin`
 
  ![image.png](/.attachments/image-10bb0ea3-2528-4839-89a0-4c2bd055c356.png)
 
```
sync
sudo reboot -f
```

