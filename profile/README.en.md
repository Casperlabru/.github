# CasperLab developer tools

Manage VPS, hosting, domains and DNS with the [CasperLab API](https://lk.casperlab.ru/docs/api). [Download the CLI](https://github.com/Casperlabru/casperlab-go/releases/latest) or choose a library for your application.

[Website](https://casperlab.ru) · [API documentation](https://lk.casperlab.ru/docs/api) · [Русский](https://github.com/Casperlabru)

## First request

Put the CLI on your PATH as `casperlab`. Create a token with the `vps:read` scope in the customer portal and run the following in Bash to list your servers.

```bash
read -rsp 'CasperLab API token: ' CASPERLAB_API_TOKEN
export CASPERLAB_API_TOKEN
casperlab vps list --json
unset CASPERLAB_API_TOKEN
```

## Projects

| Project | Use it to |
| --- | --- |
| [CLI and Go SDK](https://github.com/Casperlabru/casperlab-go) | Manage services from your shell or a Go application |
| [Python SDK](https://github.com/Casperlabru/casperlab-python) | Monitor services and generate spending reports |
| [TypeScript and JavaScript SDK](https://github.com/Casperlabru/casperlab-js) | Integrate the API into Node.js applications |
| [PHP SDK](https://github.com/Casperlabru/casperlab-php) | Make API requests from PHP using cURL |
| [Terraform Provider](https://github.com/Casperlabru/terraform-provider-casperlab) | Define infrastructure, DNS records and hosting settings in HCL |
| [Ansible Collection](https://github.com/Casperlabru/casperlab-ansible) | Discover hosts and run playbooks |
| [MCP Server](https://github.com/Casperlabru/casperlab-mcp) | Connect AI assistants with read-only access by default |
| [CasperLab Examples](https://github.com/Casperlabru/casperlab-examples) | Preview API calls offline and try automation recipes |

## Support and security

Use a separate least-privilege token for each integration. Report bugs in the relevant repository's Issues. Report vulnerabilities and account problems privately through [customer support](https://lk.casperlab.ru/). Keep credentials and signed URLs out of public reports.
