This wiki contains information related to the mini-Internet project.
The project is adapted from the Routing Project used for the [Communication Networks Course](https://comm-net.ethz.ch/) at ETH Zurich, for the NUS CS3103 Computer Networks Practice course taught by Prof. [Chan Mun Choon](https://www.comp.nus.edu.sg/~chanmc/).

<!-- The project is imported and properly modified for CS3103 course in National University of Singapore taught by Prof. Chan Mun Choon from [NUS-CIR Group](https://www.comp.nus.edu.sg/~chanmc/). -->

## Project Overview

In this project, you will build and operate your very own mini-Internet 
together with more than 170 of your fellow classmates. Your main goal? Enabling
end-to-end connectivity across 70 Autonomous Systems (ASes) composed
of thousands of (virtualized) network devices. In doing so, you will experiment with the most
common switching and routing technologies used on the Internet today. You will
also face the same challenges actual network operators experience every day.

To reach Internet-wide connectivity, you will first need to enable internal
connectivity, **within** your own AS, before interconnecting your AS with
other ASes, managed by other groups of students. To establish connectivity
**within** your AS, you will configure IPv4 and IPv6 addresses and use Open
Shortest Path First (OSPF). To establish connectivity **across** different
ASes, you will use the only inter-domain routing protocol available today: the
Border Gateway Protocol (BGP). Throughout the project, you will also
have to ensure that traffic follows the **business relationships** and that routing
is **secured**. At the end of the project, end-hosts should
be able to communicate with each other, independently of the AS they are
located in.

To help you, we have pre-built a base network topology on top of virtual
layer-2 switches, running [Open vSwitch](https://www.openvswitch.org/) and
virtual routers, running the [FRRouting software routing suite](https://frrouting.org/).
You will configure the virtual switches and routers through a Command Line Interface (CLI).
This interface is virtually identical to the one used by actual network operators.

<!-- ## Your Assignments

This project is divided into three assignments (which will be released gradually):

- Assignment 1: IP subnetting/ addressing (5 marks)
- Assignment 2: Intra-domain Routing (10 marks)
- Assignment 3: Inter-domain Routing (15 marks)

You are expected to work on the project in groups of up to 3 members. 
-->

## About this Wiki

This wiki consists of three parts: 

- 1.0 Project Introduction
   - [General instructions](1.1._general_instruction) about the project.
   - An [overview](1.2_your_mini_internet) of the mini-Internet and the network you will configure.
<!-- - [The tasks you need to solve](3.1._outline), including what to include in your final report, and submission instruction. -->
- 2.0 Tutorials 
   - [Access your devices](2.0._accessing_your_device) such as routers, switches and hosts.
   - [Built-in tools](2.1._tools) you can use for this project, such as measurement container and mini-internet homepage for checking connectivity and more.
   - [Configure a host](2.2._configuring_a_host) to e.g., assigning an IP address.
   - [Configure an Open vSwitch](2.3._configuring_open_vswitch) to enable layer 2 connectivity.
   - [Configure 6in4 tunnels](2.4._configuring_6in4_tunnels) to allow IPv6 traffic to be forwarded over an IPv4 network.
   - Configure IP routers to establish layer 3 connectivity within one AS and between ASes. More precisely, this part of the tutorial covers:
      * [The FRRouting CLI](2.5.1._FRRouting_cli) which you use to configure the routers.
      * [Interface configuration](2.5.2._configure_router_interfaces), e.g. how you can configure IP addresses.
      * [Static route configuration](2.5.3._configure_static_routers.md) to precisely steer the forwarding behavior of certain traffic.
      * [OSPF configuration](2.5.4._configure_ospf) to establish connectivity within your AS.
      * [BGP configuration](2.5.5._configure_bgp) to establish connectivity between different ASes.
      * [BGP policies](2.5.6._configure_bgp_policies) to give you more control over how the traffic is forwarded inside your AS.
- 3.0 [FAQ](4._FAQ)


<!-- The tutorial section explains how to: -->

<!-- - [Access your devices](2.0._accessing_your_device) such as routers, switches and hosts.
- [Built-in tools](2.1._tools) you can use for this project, such as measurement container and mini-internet homepage for checking connectivity and more.
- [Configure a host](2.2._configuring_a_host) to e.g., give it an IP address.
- [Configure an Open vSwitch](2.3._configuring_open_vswitch) to enable layer 2 connectivity.
- [Configure 6in4 tunnels](2.4._configuring_6in4_tunnels) to allow IPv6 traffic to be forwarded over an IPv4 network.
- Configure IP routers to establish layer 3 connectivity within one AS and between ASes. More precisely, this part of the tutorial covers:
   * [The FRRouting CLI](2.5.1._FRRouting_cli) which you use to configure the routers.
   * [Interface configuration](2.5.2._configure_router_interfaces), e.g. how you can configure IP addresses.
   * [Static route configuration](2.5.3._configure_static_routers.md) to precisely steer the forwarding behavior of certain traffic.
   * [OSPF configuration](2.5.4._configure_ospf) to establish connectivity within your AS.
   * [BGP configuration](2.5.5._configure_bgp) to establish connectivity between different ASes.
   * [BGP policies](2.5.6._configure_bgp_policies) to give you more control over how the traffic is forwarded inside your AS. -->
<!-- - [VPN configuration](../2.-Tutorial/2.6-VPN-configuration) to show you how to access the mini-Internet over a VPN connection (for the bonus question).
- [RPKI configuration](../2.-Tutorial/2.7-RPKI-configuration) to explain you how to use RPKI to better secure your BGP routing process. -->

## Mini-Internet website

Apart from this wiki, there is also the mini-Internet website (accessible only within NUS at http://ocna0.d2.comp.nus.edu.sg) that provides the following information and tools:

- The list of the interconnections between the different ASes.
- A connectivity matrix that will tell you with whom your AS can reach.
- A BGP looking glass service, which is a service that shows you the routing tables of nearly every router in the mini-Internet.
- A BGP policy analyzer that highlights ASes which implement BGP policies violating the expected business relationships.
<!-- - A link to the website of your Certificate Authority, from where you can issue Route Origin Authorizations using RPKI. -->

We describe these tools and explain when and how to use them in [ 2.1 Tools to help you](2.1._tools).

