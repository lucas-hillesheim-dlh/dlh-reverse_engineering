# Reverse Engineering Projects — Digital Learning Hub (DLH) Luxembourg

Reverse engineering and malware analysis projects from the **Cybersecurity program at Digital Learning Hub, Belval (Luxembourg)**, completed in **October 2026** by **Lucas Hillesheim**.

- Main repository with all other projects: [dlh-cyber_security](https://github.com/lucas-hillesheim-dlh/dlh-cyber_security)
- Related: [dlh-mobile_Security](https://github.com/lucas-hillesheim-dlh/dlh-mobile_Security)

> All samples were analysed in isolated lab environments provided by the school.

---

## Highlights

- **Android malware analysis:** decompiled an obfuscated APK and identified an input-capture routine. A Jetpack Compose `TextField` callback wrote every change of the field to a hidden file in the app's private storage. I documented the call chain, the scope (in-app only, not system-wide) and the absence of network exfiltration.
- **Static analysis of binaries:** recovered hidden values by reading the disassembly and porting the decoding routine to Python (see [`static_analysis/task4-script.py`](static_analysis/task4-script.py)).
- **ELF tooling:** Bash script that validates an ELF file and extracts its header information and entry point with `readelf` (see [`re_fundamentals/get_entry_point.sh`](re_fundamentals/get_entry_point.sh)).

## Projects

| Project | Folder |
|---|---|
| Reverse Engineering Fundamentals (ELF format, headers, entry point, linked libraries) | [re_fundamentals](re_fundamentals/) |
| Static Analysis in Reverse Engineering | [static_analysis](static_analysis/) |
| Dynamic Analysis in Reverse Engineering | [dynamic_analysis](dynamic_analysis/) |
| Malware Analysis in Reverse Engineering | [malware_analysis](malware_analysis/) |
| Static Analysis in Mobile Security | [static_analysis_in_mobile_security](static_analysis_in_mobile_security/) |

## Tools & techniques used

Ghidra, radare2, GDB, `readelf`, `objdump`, `strings`, jadx, apktool, Python, Bash — static and dynamic analysis, decompilation, deobfuscation, algorithm reconstruction.

## Contact

**Lucas Hillesheim** · lucashillesheim@proton.me
