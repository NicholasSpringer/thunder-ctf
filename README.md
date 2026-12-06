# Thunder CTF
Thunder CTF is a computer security CTF that teaches players about Google Cloud Platform security.
To get more information or the play the CTF, visit the website: [thunder-ctf.cloud](https://thunder-ctf.cloud)

### Level Development
Thunder CTF was built to be extensible, and we encourage players to make their own levels.
- [Level Development Guide](https://github.com/NicholasSpringer/thunder-ctf/wiki)

Levels are Terraform modules in `modules/`, deployed with `./run-level.sh <level>` and removed with `./destroy-level.sh`.
Levels not yet ported from the retired Deployment Manager framework are archived in `modules/legacy-dm/`.

### CTFs included
- [Least Privileges](https://thunder-ctf.cloud/leastprivilege)
- [Cloud Audit](https://asokamoto.github.io/CloudAuditCTFs)
