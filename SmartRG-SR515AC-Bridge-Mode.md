VDSL Bridged
Navigate to the modem's web interface. ([http://192.168.1.1](https://community.teksavvy.com/home/leaving?allowTrusted=1&target=http%3A%2F%2F192.168.1.1))
Click on the Advanced Configuration link. (Top right corner)
Enter the Admin username and password. (admin/admin)
Click on Wireless and uncheck the Enable box.
Click on Apply/Save.
Click on the Advanced Setup link.
Click on the WAN Service link.
If there is anything present in the Wide Area Network (WAN) Service Setup table, check the Remove box(es) and click the Remove button.
Click on the Layer2 Interface link.
Click on the ATM Interface link.
If there is anything present in the DSL ATM Interface Configuration table, check the Remove box(es) and click the Remove button.
Click on the PTM Interface link.
If there is anything present in the DSL PTM Interface Configuration table, check the Remove box(es) and click the Remove button.
Click the Add button.
Check the Path0 (Fast) and Path1 (Interleaved) boxes. (This step may not be applicable on some firmware versions)
Click Apply/Save.
Click the WAN Service link.
Click the Add button.
Select the appropriate WAN Service Interface Configuration value from the drop down list:
PTM = VDSL
Click Next.
Select Bridging.
Set the 802.1P Priority field to 1 for Ontario and Quebec / Alberta and British Columbia -1
Set the 802.1Q VLAN ID field to 35 for Ontario and Quebec / Alberta and British Columbia -1
Click Next.
Click Apply/Save (WAN Setup - Summary page)


https://community.teksavvy.com/kb/articles/40-smartrg-dsl-configuration