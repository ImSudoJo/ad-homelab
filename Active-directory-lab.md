# Active Directory Domain Build, GPO, and a DNS Failure I Caused On Purpose

Built a two-VM AD environment from the ground up to fill a hole in my portfolio. Hands-on AD experience comes up in just about every help desk interview I've had, and until now the best I could point to was "I learned it in a class." Picks up right where the VM setup lab left off.

**Environment:** VMware Workstation 17, VMnet2 (host-only, `192.168.50.0/24`, no DHCP), DC01 at `192.168.50.10`, CLIENT01 on Windows 11 Enterprise. Domain: `sudojo.local`.

## Standing up the domain controller

Installed the AD DS role on DC01 through Server Manager, then ran the post-deployment config to promote it into a brand new forest, `sudojo.local`. DNS comes along for the ride automatically with AD DS, so the second DC01 finished rebooting it was already the authoritative name server for the domain. Nothing extra to install.

*Screenshot: Server Manager / DCPromo completion*

## Getting CLIENT01 into the domain

Before I could even open System Properties, CLIENT01 needed its DNS pointed at DC01 (`192.168.50.10`). Skip that step and the client has no idea where to even look for the domain. After that it's the usual: System Properties → Change → Domain → `sudojo.local`, log in, reboot.

I didn't just take the client's word for it that the join worked. On CLIENT01:

```
Get-ComputerInfo | Select CsDomain, CsDNSHostName

CsDomain     CsDNSHostName
--------     -------------
sudojo.local CLIENT01
```

That confirms the client thinks it joined, but the real check is on DC01, in Active Directory Users and Computers (`dsa.msc`), under `sudojo.local` → Computers, where CLIENT01 needs to actually show up as a registered object. It did.

*Screenshot: ADUC on DC01, CLIENT01 listed under Computers*

## Group Policy: a login banner

I weighed this against a wallpaper push for about five seconds. Wallpaper's easy and looks nice in a screenshot, but a login banner is an actual control you'd find in a real environment, and it lines up with a Security+ objective on access banners under governance. Banner won, no contest.

On DC01, Group Policy Management (`gpmc.msc`) → new GPO, "Login Banner Policy," set under Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options ("Interactive logon: Message title/text for users attempting to log on"). Linked it at the domain root so it's not something I have to remember to reapply per machine.

Forced it down with `gpupdate /force` on CLIENT01 and confirmed with `gpresult`. Banner showed up on the login screen exactly as written.

*Screenshot: login banner on CLIENT01's lock screen*

## Breaking DNS on purpose

Setting things up correctly doesn't tell anyone how I handle it when something's wrong. So I broke something, on purpose, and wrote down what fixing it actually looked like.

Changed CLIENT01's DNS setting away from `192.168.50.10`. That's enough to tank its ability to resolve anything on the domain. Confirmed it two ways, `ping sudojo.local` and `nslookup` both came back empty. `gpupdate /force` also failed to reach the domain, which lines up with a name resolution problem specifically rather than the network being down altogether, since CLIENT01 could still hit DC01 fine by raw IP.

*Screenshot: failed ping/DNS resolution, the "before" shot*

Fix was simple: put the DNS setting back to `192.168.50.10`. Ran `ping sudojo.local` again and got a clean resolution straight back to `192.168.50.10`.

*Screenshot: successful ping, "after," side by side with the broken one*

Ran `gpupdate /force` once more just to be sure, and it went through clean this time. Good confirmation that the domain relationship was actually fixed and not just quietly still broken underneath.

## Takeaway

If I only get to talk about one part of this lab in an interview, it's the DNS break/fix. It's the single most common "the domain's acting weird" ticket you'll ever get, and walking through how I isolated it (ping vs. nslookup vs. gpupdate, ruling out a connectivity issue before assuming a resolution issue) says a lot more than "I followed the install wizard."
