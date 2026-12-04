# Cisco Catalyst 9200/9300 TFTP Upgrade Troubleshooting

## Problem

The switch can ping the TFTP server, but copying the IOS-XE image over TFTP fails.

This lab explains why that happens, how to fix it, and how to complete the upgrade in **install mode**.

## What this covers

- Why a successful ping does not guarantee a working TFTP transfer
- Common causes of TFTP copy failures and how to fix them
- Lab practice steps
- IOS-XE install-mode upgrade procedure

## Full guide

📄 [Catalyst 9200/9300 TFTP Upgrade Troubleshooting (PDF)](Catalyst-9200-9300-TFTP-Upgrade-Troubleshooting.pdf)

## Key commands

```
ping <tftp-server-ip>
copy tftp: flash:
show flash:
show version
show install summary
install add file flash:<image.bin> activate commit
```

## Platform

Cisco Catalyst 9200 / 9300 running IOS-XE
