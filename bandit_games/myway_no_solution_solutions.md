cat << 'EOF' > bandit-games/README.md
# OverTheWire: Bandit — Concept Notes (Levels 0–11)

> **Spoiler Policy:** In accordance with OverTheWire guidelines, these notes contain zero passwords, flags, or copy-paste command solutions—only the core Linux and security concepts practiced at each stage.

| Level | Core Concept & Takeaway |
| :--- | :--- |
| **0** | Connecting to the server through a secure shell and finding the flag inside. |
| **1** | Sometimes it is useful to explain to the program that we are talking about a file and not a flag. |
| **2** | When there are spaces in the name, tell the program that each word is part of the same address. |
| **3** | Sneaky files are best left alone, unless they contain the flag. That's when we show all the files. |
| **4** | Using a chance to scan the file type to find the human-readable part. |
| **5** | Filter for the unique criteria when finding files inside a massive directory to make things simpler. And when in doubt, `man`. |
| **6** | Throw all the errors straight into the void to make the search cleaner. |
| **7** | Searching keywords, tokens, and passwords in a large file makes vulnerabilities easier to spot. |
| **8** | Sort all lines in order to filter out duplicates and expose the unique one. |
| **9** | Only look through the human-readable characters and remove anything that isn't preceded by at least two `=`. |
| **10** | Decode the encoded file. |
| **11** | Just climb down the way you came up from. |
EOF
