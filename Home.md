#format wiki
#language en

<<TableOfContents>>

= NSX Resources  =

''' It lists the useful stuff for NSX, including CLI and pages '''

== Some links ==

 * [[ https://vswitchzero.com/2018/01/08/ten-tips-for-a-successful-nsx-upgrade/ | Tips for NSX upgrade]]
 * [[ https://telecomoccasionally.wordpress.com/2015/01/11/nsx-for-vsphere-vxlan-control-plane-modes-explained/ | NSX BUM Trraffic ]]

== NSX Official Docs ==
 * NSX Admin Guide
 * NSX Design Guide
 * NSX CLI
 * NSX API
 * NSX Config Maximum
 * NSX Troubleshoot Guide


== NSX6.2.2 Known Issues ==
 * NSX manager high CPU, https://kb.vmware.com/kb/2145934
 * Duplicated VTEP after VC reboot, https://kb.vmware.com/kb/2144605
 * Controller re-keying causing controller down time, https://kb.vmware.com/kb/2146973
 * Flow monitoring overflow – this can also result in high  CPU, https://kb.vmware.com/kb/2091376
 * vmotion may trigger network disruption after upgrade, https://kb.vmware.com/kb/2146227

== All About DLR ==

 * DLR Packet Walk, https://docs.vmware.com/en/VMware-NSX-for-vSphere/6.2/com.vmware.nsx.troubleshooting.doc/GUID-3D5B1AAC-6408-4B41-8691-7D5D51A51D23.html
 * DLR ARP entries age out due to directed ARP dropped, https://ikb.vmware.com/s/article/2150888
 * DLR and ARP Suppression, https://vswitchzero.com/2018/01/04/nsx-dlr-and-arp-suppression/
 * DLR takes 1 secs for ARP resolution, https://kb.vmware.com/s/article/2151374
 * net-vdl2 & net-vdr, https://docs.google.com/spreadsheets/d/1ggdoe9LMhSwhnaydLBrrnXKOON-Yk9C4E6o_6YgMQI4/edit#gid=0

= Useful Troubleshoot Tools =

== Use curl to run REST API call ==

 * curl -k -H "X-NSX-Username:admin" 'http://localhost:7441/api/4.0/edges' | xmllint --format -

== VMware Power Shell ==

 * The script to copy a file from a VM 
 -- C:\> Copy-VMGuestFile -GuestToLocal -VM $vm -Source "/etc/fstab" -Destination "C:\FTP-SRV\" -GuestUser "root" -GuestPassword "RootPassword"

== Troubleshoot High CPU ==
 * The below is script is used to capture the high CPU issue at live

{{{
#!/bin/bash
outputfile=$(mktemp --tmpdir=/tmp top.XXXX)
top -Hbcn1 > "${outputfile}"
tail -f /var/log/nsx-tcserver-wrapper.log >> "${outputfile}" &
TAILPID="$!"
kill -3 $(pgrep -f "jre.*nsx-tcserver")
sleep 1s #To make sure the dump is dumped...
kill -9 $TAILPID  

}}}

 * Use this command to analysis the wrapper log for thread dump
{{{
grep -B1 RUNNABLE /var/log/nsx-tcserver-wrapper.log | grep "2017/07/15 09"
}}}

== Packet Capture ==

=== ESX CLI ===
 * # pktcap-uw --uplink vmnic1 -o - | tcpdump-uw -nr - icmp

=== Edge CLI ===
 * # debug packet display interface vNic_1 src_host_191.168.192.168_and_icmp
