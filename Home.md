Welcome to the ext4-analyze-for-hot-extension.sh wiki!


How use it ? 

./ext4-analyze-for-hot-extension.sh path_lv_complete target_size 

You must be root :
<code>
# ./ext4-analyze-for-hot-extension.sh /dev/myvg/mylv 10G
</code>

Result : 
Tell if yes or no you can extend your FS without umount lv. 
It works for ext4 only.