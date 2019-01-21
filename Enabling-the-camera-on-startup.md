# To enable the camera on startup, follow these commands
`~: sudo nano /boot/config.txt`
## then, add this code to the bottom of the page 
`gpu_mem=128`

`disable_camera_led=1`

`start_file=start_x.elf`

`fixup_file=fixup_x.dat`