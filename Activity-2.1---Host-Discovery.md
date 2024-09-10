## Roadmap

This lab introduced us to using some CLI host discovery tools fping, nmap, and ping. As well as what the processes of these commands are.

## Lab Notes

Starting off with ping, its the most basic host discovery tool. Useful for seeing if a host is at least online and responsive to outside communication. We also utilized Wireshark to look behind the scenes at the actual data packets and see the information behind them.
<img width="725" alt="Capture" src="https://github.com/user-attachments/assets/b07bb862-2668-4a16-af6d-ac2df252a4e7">

We then used ping in a deeper manner by creating a one liner to make ping sweep through a range of IP addresses and record the ones it could reach within a .txt file. The largest hurdle with this was honestly trimming down the output to a more readable format.

`for ip in $(seq 2 50); do ping -c 1 10.0.5.$ip | grep "64 bytes" | cut -d " " -f 4 |  tr -d ":" | >> sweep.txt ; `

<img width="165" alt="Capture27" src="https://github.com/user-attachments/assets/6b2b93c1-3f79-453b-88b1-f70d2af0d2ed">
