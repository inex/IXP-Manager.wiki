As explained in [the route collector documentation](Route Collector), you need a base configuration for Quagga. Here is such a sample (and basic) configuration.

Note that the prefix lists below are updated by the default templates:

    ! Quagga Route Collector - Sample Configuration
    !
    ! https://github.com/inex/IXP-Manager/wiki/Route-Collector
    !
     hostname rc
     password CHANGEME
     enable password CHANGEME
     log file /var/log/quagga/rc.log
     log stdout
     log syslog
     log timestamp precision 2
     service password-encryption
     !
     router bgp 65500
      bgp router-id 192.0.2.1
      bgp log-neighbor-changes
      no bgp default ipv4-unicast
      neighbor pg-rc-v4 peer-group
      neighbor pg-rc-v4 activate
      neighbor pg-rc-v4 soft-reconfiguration inbound
      neighbor pg-rc-v4 prefix-list ipv4-martians in
      neighbor pg-rc-v4 prefix-list ipv4-deny-all out
      neighbor pg-rc-v6 peer-group
     !
      address-family ipv6
      neighbor pg-rc-v6 activate
      neighbor pg-rc-v6 soft-reconfiguration inbound
      neighbor pg-rc-v6 prefix-list ipv6-ebgp-relaxed in
      neighbor pg-rc-v6 prefix-list ipv6-deny-all out
      exit-address-family
     !
     ip prefix-list ipv4-deny-all seq 5 deny any
     ip prefix-list ipv4-martians seq 5 deny 0.0.0.0/8 le 32
     ip prefix-list ipv4-martians seq 10 deny 10.0.0.0/8 le 32
     ip prefix-list ipv4-martians seq 15 deny 100.64.0.0/10 le 32
     ip prefix-list ipv4-martians seq 20 deny 127.0.0.0/8 le 32
     ip prefix-list ipv4-martians seq 25 deny 169.254.0.0/16 le 32
     ip prefix-list ipv4-martians seq 30 deny 172.16.0.0/12 le 32
     ip prefix-list ipv4-martians seq 35 deny 192.0.0.0/24 le 32
     ip prefix-list ipv4-martians seq 40 deny 192.0.2.0/24 le 32
     ip prefix-list ipv4-martians seq 45 deny 192.168.0.0/16 le 32
     ip prefix-list ipv4-martians seq 50 deny 198.18.0.0/15 le 32
     ip prefix-list ipv4-martians seq 55 deny 203.0.113.0/24 le 32
     ip prefix-list ipv4-martians seq 60 deny 224.0.0.0/4 le 32
     ip prefix-list ipv4-martians seq 65 deny 240.0.0.0/4 le 32
     ip prefix-list ipv4-martians seq 70 deny 255.255.255.255/32
     ip prefix-list ipv4-martians seq 75 deny 0.0.0.0/32
     ip prefix-list ipv4-martians seq 80 permit any
     !
     ipv6 prefix-list ipv6-deny-all seq 5 deny any
     ipv6 prefix-list ipv6-ebgp-relaxed seq 5 deny 3ffe::/16 le 128
     ipv6 prefix-list ipv6-ebgp-relaxed seq 10 deny 2001:db8::/32 le 128
     ipv6 prefix-list ipv6-ebgp-relaxed seq 15 permit 2001::/32
     ipv6 prefix-list ipv6-ebgp-relaxed seq 20 deny 2001::/32 le 128
     ipv6 prefix-list ipv6-ebgp-relaxed seq 25 permit 2002::/16
     ipv6 prefix-list ipv6-ebgp-relaxed seq 30 deny 2002::/16 le 128
     ipv6 prefix-list ipv6-ebgp-relaxed seq 35 deny ::/8 le 128
     ipv6 prefix-list ipv6-ebgp-relaxed seq 40 deny fe00::/9 le 128
     ipv6 prefix-list ipv6-ebgp-relaxed seq 45 deny ff00::/8 le 128
     ipv6 prefix-list ipv6-ebgp-relaxed seq 50 permit 2000::/3 le 48
     ipv6 prefix-list ipv6-ebgp-relaxed seq 55 deny ::/0 le 128
     ipv6 prefix-list ipv6-ebgp-relaxed seq 60 permit any
     !
     access-list 10 remark Mgmt Access
     access-list 10 permit 192.168.0.0 0.0.0.255
     access-list 10 deny any
     !
     line vty
      exec-timeout 180 0
      access-class 10
     !
