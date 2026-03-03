---

## **Frequently Asked Questions (FAQ)**

```markdown
# Frequently Asked Questions

### The antivirus is complaining about the program. Is it a virus?

**No, it's a false positive.** The program is built using PyInstaller, which packages Python and libraries into a single `.exe`. This behavior is sometimes perceived by antiviruses as suspicious. The source code is fully open, the program only reads system information and does not change anything. If your antivirus blocks the file - add it to exceptions or use the "Run anyway" button.

### Why is the information about the video card not displayed?

The GPU requires the `GPUtil` library and installed NVIDIA drivers. If you have a different video card (AMD, Intel), GPUtil may not work. In this case, the GPU section will be skipped.

### Printing does not work in Linux/macOS

The program tries to use the `lp` command. Make sure that the system is configured for printing and the command is available in the terminal.

### Is it possible to add other languages?

Yes, you can add the `TRANSLATIONS` dictionary in the code. The format is simple: add a new language key (for example, 'de') and translate all the strings.

### The program does not start and gives an error

Make sure that you have all the necessary libraries installed (if you are running from the sources). If you are using a ready-made `.exe`, make sure that the file is not damaged and the antivirus has not deleted it. Try to rebuild the program or download the latest version from Releases.

### Where is the configuration saved?

In the `config.json` file in the program folder. If you move the `.exe` to another location, a new file will be created.

### Is it possible to run the program without a window interface?

No, this is a graphical application. Another tool can be used for the command line.