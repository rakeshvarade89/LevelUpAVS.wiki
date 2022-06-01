# Type of Migrations
Virtual Machines can be moved to and from VMware HCX-activated data centers using multiple migration technologies.
## VMware HCX Bulk Migration
This migration method uses the VMware vSphere Replication protocols to move the virtual machines to a destination site.<br>
	• The Bulk migration option is designed for moving virtual machines in parallel.<br>
	• This migration type can set to complete on a pre-defined schedule.<br>
	• The virtual machine runs at the source site until the failover begins. The service interruption with the bulk migration is equivalent to a reboot.<br>
## VMware HCX vMotion
This migration method uses the VMware vMotion protocol to move a virtual machine to a remote site.<br>
	• The vMotion migration option is designed for moving single virtual machine at a time.<br>
	• Virtual machine state is migrated. There is no service interruption during the VMware HCX vMotion migration.<br>
## VMware HCX Cold Migration
This migration method uses the VMware NFC protocol. It is automatically selected when the source virtual machine is powered off.<br>
## VMware HCX Replication Assisted vMotion
VMware HCX Replication Assisted vMotion (RAV) combines advantages from VMware HCX Bulk Migration (parallel operations, resiliency, and scheduling) with VMware HCX vMotion (zero downtime virtual machine state migration).
## VMware HCX OS Assisted Migration
This migration method provides for the bulk migration of guest (non-vSphere) virtual machines using OS Assisted Migration to VMware vSphere on-premise or cloud-based data centers. Activating this service requires additional HCX licensing.


# Licensing
<html>
<body>
<!--StartFragment--><div class="rhs rhs-container col-md-8 col-lg-7" style="box-sizing: border-box; position: relative; width: 746.667px; padding-right: 15px; padding-left: 15px; flex: 0 0 58.3333%; max-width: 58.3333%; display: block; color: rgb(51, 51, 51); font-family: Metropolis, &quot;Avenir Next&quot;, &quot;Helvetica Neue&quot;, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="rhs-center article-wrapper" style="box-sizing: border-box; margin-bottom: 10px;"><main role="main" style="box-sizing: border-box; display: block;"><article role="article" aria-labelledby="GUID-32AF32BD-DE0B-4441-95B3-DF6A27733EED__GUID-9a7e2c57-c2b7-48d3-b2c3-f01ad1374a46" style="box-sizing: border-box; display: block;"><div class="body conbody" id="GUID-32AF32BD-DE0B-4441-95B3-DF6A27733EED__GUID-0BA55444-A85A-48C2-922D-C901D5E1EF31" style="box-sizing: border-box;"><div class="p" id="GUID-32AF32BD-DE0B-4441-95B3-DF6A27733EED__P_10B2B831-0D85-4879-A724-EC015DF85F30" style="box-sizing: border-box; margin-top: 1em;"><div class="wrap-table-overflow" style="box-sizing: border-box; overflow-x: auto; display: block;">

Advanced Services | Description
-- | --
Interconnect | This service creates and secures connections between HCX installations, supporting management, migration, replication, and disaster recovery operations. This service is deployed as a virtual appliance.
WAN Optimization | The WAN Optimization service works with the HCX Interconnect service to improve the network performance through a combination of deduplication, compression, and line conditioning techniques. This service is deployed as a virtual appliance.
Network Extension | This service extends the Virtual Machine networks from an HCX source site to an HCX remote site. Virtual Machines that are migrated or created on the extended segment at the remote site are Layer 2 adjacent to virtual machines placed on the origin network. This service is deployed as a virtual appliance.
Bulk Migration | This service uses VMware vSphere Replication protocol to move virtual machines in parallel between HCX sites.
vMotion Migration | This migration method uses the VMware vMotion protocol to move a single virtual machine between HCX sites with no service interruption.
Disaster Recovery | The HCX Disaster Recover service replicates and protects virtual machines to a remote data center.

</div></div></div></article></main></div><div class="rhs-bottom" style="box-sizing: border-box;"><div class="topic-navigation my-2 row" style="box-sizing: border-box; display: flex; flex-wrap: wrap; margin-right: -15px; margin-left: -15px; margin-top: 0.5rem !important; margin-bottom: 0.5rem !important;"><div class="col-6 text-left prev-topic-nav" style="box-sizing: border-box; position: relative; width: 373.333px; padding-right: 15px; padding-left: 15px; flex: 0 0 50%; max-width: 50%; text-align: left !important;"><a class="prev-topic" href="https://docs.vmware.com/en/VMware-HCX/4.1/hcx-user-guide/GUID-A7E39202-11FA-476A-A795-AB70BA821BD3.html" style="box-sizing: border-box; color: rgb(0, 114, 163); text-decoration: none; background-color: transparent; transition: all 0s ease 0s; outline: 0px; display: block;"><i class="fa fa-angle-double-left" aria-hidden="true" style="box-sizing: border-box; transition: all 0s ease 0s; text-decoration: none; outline: 0px; display: inline-block; font-style: normal; font-variant: normal; font-weight: normal; font-stretch: normal; line-height: 1; font-family: FontAwesome; font-size: inherit; text-rendering: auto; -webkit-font-smoothing: antialiased;"></i><span> </span><span data-i18n="" data-i18n-previous="" style="box-sizing: border-box;"></span></a></div><div class="col-6 text-right next-topic-nav" style="box-sizing: border-box; position: relative; width: 373.333px; padding-right: 15px; padding-left: 15px; flex: 0 0 50%; max-width: 50%; text-align: right !important;"><a class="next-topic" href="https://docs.vmware.com/en/VMware-HCX/4.1/hcx-user-guide/GUID-C4CC758B-CAA4-42B9-92C3-9F16D10E25C5.html" name="&amp;lpos=Tech Pub_content link_GUID-C4CC758B-CAA4-42B9-92C3-9F16D10E25C5 : 223" onclick="s_objectID='Tech Pub_content link_GUID-C4CC758B-CAA4-42B9-92C3-9F16D10E25C5 : Next Page : 223'" style="box-sizing: border-box; color: rgb(0, 114, 163); text-decoration: none; background-color: transparent; transition: all 0s ease 0s; outline: 0px; display: block;"><span data-i18n="" data-i18n-next="" style="box-sizing: border-box;"></span><span> </span><i class="fa fa-angle-double-right" aria-hidden="true" style="box-sizing: border-box; transition: all 0s ease 0s; text-decoration: none; outline: 0px; display: inline-block; font-style: normal; font-variant: normal; font-weight: normal; font-stretch: normal; line-height: 1; font-family: FontAwesome; font-size: inherit; text-rendering: auto; -webkit-font-smoothing: antialiased;"></i></a></div></div></div></div><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

Enterprise Services | Description
-- | --
Mobility Groups | This service supports assembling one or more virtual machines into logical sets for migration and monitoring as a group. Group migration provides the flexibility to manage migrations by application, network, or other aspects of your environment.
OS Assisted Migration | This migration service moves Linux- or Windows-based non-vSphere guest virtual machines from their host environment to a VMware vSphere data center.This service comprises two appliances. The HCX Sentinel Gateway appliance is deployed the source site, and the HCX Sentinel Data Receiver appliance at the destination site.This service also requires the installation of HCX Sentinel software on each guest machine.
Replication Assisted vMotion (RAV) | This service uses both VMware Replication and vMotion technologies for large-scale, parallel migrations with no service interruption.
Site Recovery Manager (SRM) Integration | This service integrates HCX functionality with the VMware SRM for protection and recovery operations.
Traffic EngineeringApplication Path ResiliencyTCP Flow Conditioning | VMware HCX provides settings for optimizing network traffic for HCX Interconnect and Network Extension services.The Application Path Resiliency service creates multiple tunnel flows, for both Interconnect and Network Extension traffic, those may follow multiple paths across the network infrastructure from the source to the destination data centers. The service then intelligently forwards traffic through the tunnel over the optimal path and dynamically switches between tunnels depending on traffic conditions.The TCP Flow Conditioning service adjusts the segment size during the TCP connection handshake between end points across the Network Extension. This optimizes the average packet size to reduce fragmentation and lower the overall packet rate.
Mobility Optimized Networking (MON) | MON is an enterprise capability of the VMware HCX Network Extension (HCX-NE) feature. MON enables optimized application mobility for virtual machine application groups that span multiple segmented networks or for virtual machines with inter-VLAN dependencies, as well as for hybrid applications, throughout the migration cycle. Migrated virtual machines can be configured to access the internet and cloud provider services optimally, without experiencing the network tromboning effect.

<!--EndFragment-->
</body>
</html>