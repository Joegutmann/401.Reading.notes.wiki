Diving deeper into powershell vulnerabilities.

### What is one of the major advantages of PowerShell Empire?

- It allowed to attacker to hide within the network and still communicate with encrypted coms to the command and control.

### What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?

- PS Empire seems to have been very popular with APT entities. Hades, Fin7, Trickbot, and more utilized the framework of PSE. I think it would fall along several of the stages of the kill chain. At minimal it would fit among C2 and Actions/objectives with the ability to do more. It sounds like if you wanted to, you could let this sit on their network for an extended time and exfiltrate data, potentially alter, and then whenever desired move onto the final stages. A pretty useful tool for actions on both sides.

### What are the four main components needed to pull off an attack using PS Empire?

- It requires a Listener, Stager, Agent, and a MNodule. 

# I would like to learn more about how the companies that were targeted by PSE were susceptible to the attacks with this being such a public framework.

- Resources: https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/ // https://www.hackingarticles.in/hacking-with-empire-powershell-post-exploitation-agent/