As explained in [the AS112 documentation](AS112), you need a base configuration for Quagga. Here is such a sample configuration.

    hostname myixp-as112
    password CHANGEME
    enable password CHANGEME
    log file /var/log/quagga/as112.log
    log stdout
    log syslog
    log timestamp precision 2
    service password-encryption
    !
    router bgp 112
     bgp router-id x.x.x.x
     bgp log-neighbor-changes
     no bgp default ipv4-unicast
     network 192.175.48.0/24
     neighbor pg-as112-v4 peer-group
     neighbor pg-as112-v4 activate
     neighbor pg-as112-v4 soft-reconfiguration inbound
     neighbor pg-as112-v4 prefix-list ipv4-martians in
     neighbor pg-as112-v4 prefix-list ipv4-as112 out
    !
    access-list 10 remark Mgmt Access
    access-list 10 permit 192.168.0.0 0.0.0.255
    access-list 10 deny any
    !
    ip prefix-list ipv4-as112 seq 5 permit 192.175.48.0/24
    ip prefix-list ipv4-as112 seq 10 deny any
    !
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
    line vty
     access-class 10
     exec-timeout 180 0
    !
