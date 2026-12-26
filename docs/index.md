# @deckyard/proxmox

A client for the [Proxmox™ VE](https://www.proxmox.com/en/proxmox-virtual-environment)
API. `get`, `post`, `put` and `delete` reach every endpoint of `/api2/json`
and return the reply's `data` as a `json.Value`. Typed verbs cover the daily
work: nodes, guests (QEMU™ VMs and LXC containers), creating and deleting them,
power actions, cloning, templates, snapshots, IP addresses, migration,
disk resizing, cloud-init, backups and restores, ISOs and container
templates, metrics, pools, HA, firewall rules, permissions and background
tasks.

**Infrastructure as Code (IaC).** Guests, cloud-init, pools, HA, firewall
rules and permissions can be provisioned from a Jennifer program kept in
version control and reviewed like any other code. The create verbs are not
idempotent: `createVm`, `createContainer` and `createPool` fail when the id
exists, and `addFirewallRule` adds a rule on every run. A re-runnable script
lists what exists first (`guests`, `pools`, `firewallRules`); `setConfig`,
`setCloudInit` and `grant` can be applied again. There is no plan or diff
step, and the deck does not detect drift.

## Conventions

Snippets assume this import:

```jennifer
import "@deckyard/proxmox/" as proxmox;

def c as proxmox.Client init proxmox.client("pve.example.com");
$c = proxmox.withToken($c, "root@pam!automation", "8d3f6c1e-...");
io.printf("%s\n", proxmox.version($c).version);
```

A `Client` is a value. `withToken`, `login` and the other `with*` functions
return a changed copy, so assign the result back to `$c`.

Parameters go in a `map of string to string`, Proxmox's names as they are.
GET and DELETE send them in the query string, POST and PUT as a form. Pass
booleans as `"1"` and `"0"`.

## Guides

| Page | What it covers |
|---|---|
| [Connecting](connecting.md) | certificates, API tokens, password and ticket, any endpoint |
| [Guests and tasks](guests.md) | finding guests, power, tasks, configuration, creating, cloning, cloud-init |
| [Backups and storage](storage.md) | backups, ISOs and templates |
| [Administration](admin.md) | monitoring, pools, high availability, firewall, users and permissions |
| [Errors](errors.md) | `ProxmoxError` and the error kinds |

## Requirements

Jennifer 0.29.0 or newer, default `jennifer` binary: the deck needs the `net`
capability, which `jennifer-tiny` lacks. Written against the API
documentation of Proxmox VE 7 and 8.

## Trademarks

Proxmox™ is a registered trademark of Proxmox Server Solutions GmbH. Other
product and company names may be trademarks of their respective owners. They
are used only to identify the products this deck works with. This deck is an
independent project, not affiliated with, sponsored or endorsed by Proxmox
Server Solutions GmbH.
