# Runbook: a device cannot reach a website

**Type:** Study reference · **Environment:** Windows · **Goal:** Narrow down the problem and record a useful handover.

## 1. Understand the problem

- Which website or service fails, and what is the exact error?
- When did it last work? Was anything changed recently?
- Does another website work on this device?
- Does the same website work on another authorized device on the same network?
- Is a company VPN or proxy required?

Record the time and scope in a [support ticket](../templates/support-ticket.md). Compare like for like: the same service, network, and VPN state.

## 2. Check the connection and configuration

Check the cable or Wi-Fi connection and airplane mode. Open Command Prompt and run:

```bat
ipconfig /all
```

Find the active adapter. Note its IP configuration, default gateway, DNS servers, and whether DHCP is enabled. An intentionally isolated network may have no default gateway; compare the settings with the network's intended design.

Keep device names, MAC addresses, internal domains, and network configuration out of public screenshots unless redacted.

## 3. Check local reachability

```bat
ping 127.0.0.1
```

This checks an IPv4 loopback response. A reply does not verify the cable, Wi-Fi, router, or internet connection.

Next, ping the **actual default gateway shown for the active adapter**. In the command below, replace `GATEWAY_IP` with that address; do not type the placeholder literally.

```text
ping GATEWAY_IP
```

A reply supports local IP reachability. A timeout is inconclusive because the device or network may block ICMP. Check other evidence before deciding that the gateway is down.

## 4. Check DNS

For a practice lookup, run:

```bat
nslookup example.com
```

For a real issue, repeat the lookup with the affected service's hostname. Record the queried name, configured resolver, answer, or exact error. A successful lookup alone does not establish that the website works. A failed lookup can indicate a resolver, connection, or domain issue; it is not proof of one specific cause.

Keep company DNS settings in place while gathering evidence. Avoid switching to a public resolver without the network owner's approval.

## 5. Check the service port

In **Windows PowerShell**, test the affected HTTPS service. This practice example uses `example.com`:

```powershell
Test-NetConnection -ComputerName example.com -Port 443 -InformationLevel Detailed
```

`TcpTestSucceeded: True` means a TCP connection to that host and port succeeded. It does not verify TLS certificates, application health, authentication, or access to every page. The command may take time when a connection fails.

## 6. Decide the next step

| Observation | Next investigation |
| --- | --- |
| Several devices lose access to several services | Shared network, upstream connection, or a known outage |
| One device fails while another succeeds under the same conditions | Local adapter, configuration, VPN/proxy, or endpoint issue |
| DNS lookup fails | Resolver reachability, configured DNS, or the requested domain |
| DNS succeeds but the TCP test fails | Route, firewall, required VPN/proxy, or service availability |
| TCP succeeds but the browser still fails | Browser error, certificate, proxy, account, or application behavior |

These are investigation directions, not confirmed diagnoses. A proxy-based environment may behave differently from a direct TCP test.

## 7. Verify or hand over

After an approved fix, retry the original user task and record the result. If unresolved, hand over the scope, timestamp, exact error, relevant checks, and any changes already made. Preserve the distinction between an observation and a suspected cause.

## References

[Microsoft: ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig) · [ping](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping) · [nslookup](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup) · [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)
