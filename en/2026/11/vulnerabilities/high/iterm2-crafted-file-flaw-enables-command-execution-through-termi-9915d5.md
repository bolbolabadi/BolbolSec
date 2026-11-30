# iTerm2 Crafted-File Flaw Enables Command Execution Through Terminal Output

![iTerm2 Crafted-File Flaw Enables Command Execution Through Terminal Output](https://cybersecuritynews.com/wp-content/uploads/2026/11/iTerm2-Remote-Code-Execution-Flaw-Lets-Hackers-Run-Malicious-Commands-by-Displaying-Crafted-Files.webp)

A security flaw in iTerm2 versions 3.6.1 through 3.7.8 can turn the act of displaying a specially crafted file into command execution. The issue affects error handling for Kitty graphics protocol requests: untrusted text and line breaks can be returned through the pseudoterminal and interpreted by the shell as input. iTerm2 3.7.9 fixes the flaw by filtering unsafe control characters. The supplied source reports no observed exploitation in the wild, but the low-friction trigger and potential execution with the user's privileges make prompt remediation important.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=iterm2-crafted-file-flaw-enables-command-execution-through-termi-9915d5)

#iTerm2 #command_injection #terminal_security #macOS #Kitty_graphics_protocol #cybersecurity