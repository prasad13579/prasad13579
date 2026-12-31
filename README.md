# Prasad Malgaonkar

**Python | Software Engineering | Network Automation**

I'm a Computer Science Engineering graduate from Maharashtra, India, with a focus on Python development, network automation and systems engineering. I build practical applications that combine software engineering, infrastructure monitoring and artificial intelligence.

## Featured projects

### Lecture Agent

A Windows desktop app that turns lectures into detailed learning notes and shorter revision guides. The interactive AI Study Companion lets readers select a passage and ask questions about it.

**Reduced the Windows installer size by 73.3%**, from 382.26 MiB to 102.11 MiB, in the private 0.1.5 release candidate.

- The Python backend processes audio in the background, transcribes English speech locally with TinyASR and filters screenshots locally.
- The React interface runs in WebView2 through PyWebView. The backend coordinates AI models for note generation and Q&A using provider APIs and the user's own keys (BYOK).
- PyInstaller packages the application and Inno Setup builds the Windows installer.

[Read the Lecture Agent documentation](https://github.com/prasad13579/lecture-agent)

![Lecture Agent reader showing a sample water cycle lesson with chapter navigation](https://raw.githubusercontent.com/prasad13579/lecture-agent/main/assets/reader.webp)

### InfraLens

A Python monitoring tool that uses the Zabbix API to assess CPU, memory, disk and network utilisation across Linux and Windows hosts.

A background worker analyses historical Linux monitoring data and stores results in SQLite. It updates affected days while the dashboard continues to serve the last completed report.

**Synthetic benchmark on 1,000 simulated Linux servers**

The incremental refresh was **approximately 46.7× faster** than full recomputation. Processing five new minutes of data took **34.65 seconds**, compared with **1,619.36 seconds** to rebuild the full report for the same period.

## Technical skills

| Area | Core skills |
| --- | --- |
| Programming | Python, C, C++, SQL |
| Software engineering | OOP, data structures and algorithms, REST APIs, Git, GitHub, debugging and testing |
| Networking | TCP/IP, subnetting, VLANs, routing, switching, OSPF, NAT, ACLs, DHCP, HSRP |
| Systems | Linux, RHEL, Ubuntu, Windows, WSL, VirtualBox |
| Databases and monitoring | PostgreSQL, SQLite, Zabbix |

### Project Technologies

I used React, WebView2, PyWebView, TinyASR, AI APIs, PyInstaller and Inno Setup in AI-assisted development of Lecture Agent.

## Current technical focus

- Solving problems in Python with data structures and algorithms
- Automating network tasks and working with Linux infrastructure
- Building AI applications that combine local processing with model APIs

## Contact

[prasadmalgaonkar123@gmail.com](mailto:prasadmalgaonkar123@gmail.com) · Maharashtra, India
