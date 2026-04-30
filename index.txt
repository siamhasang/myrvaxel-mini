#!/bin/bash

# COLORS
green='\033[1;32m'
yellow='\033[1;33m'
red='\033[1;31m'
cyan='\033[1;36m'
reset='\033[0m'

# LOADING
loading() {
echo -ne "${cyan}Processing"
for i in {1..3}; do echo -ne "."; sleep 0.3; done
echo -e "${reset}"
}

# DEPENDENCIES
deps() {
for pkg in figlet curl whois dnsutils; do
command -v $pkg >/dev/null 2>&1 || pkg install -y $pkg >/dev/null 2>&1
done
}

# BANNER
banner() {
clear
figlet "MYRVAXEL MINI" | lolcat 2>/dev/null || echo "MYRVAXEL MINI"
echo -e "${green}======================================${reset}"
echo -e "${green}       OSINT TOOLKIT | Team Best 11${reset}"
echo -e "${green}======================================${reset}"
echo -e "${red}⚠️ Use only for legal / authorized research${reset}"
echo ""
}

# MAIN MENU
main_menu() {
banner
echo -e "${yellow}[1] OSINT Tools${reset}"
echo -e "${yellow}[2] Website Analysis${reset}"
echo -e "${yellow}[3] Dork Generator${reset}"
echo -e "${yellow}[4] Network Tools${reset}"
echo -e "${yellow}[5] Quick Recon${reset}"
echo -e "${yellow}[6] Learning Hub${reset}"
echo -e "${red}[0] Exit${reset}"
echo ""
read -p "Select: " choice

case $choice in
1) osint_menu ;;
2) web_menu ;;
3) dork_menu ;;
4) net_menu ;;
5) recon_menu ;;
6) learn_menu ;;
0) exit ;;
*) echo -e "${red}Invalid!${reset}" ; sleep 1 ; main_menu ;;
esac
}

# OSINT MENU
osint_menu() {
banner
echo -e "${cyan}OSINT Tools${reset}"
echo -e "${yellow}[1] Whois Lookup${reset}"
echo -e "${yellow}[2] IP Info${reset}"
echo -e "${yellow}[3] DNS Records${reset}"
echo -e "${yellow}[4] Reverse DNS${reset}"
echo -e "${yellow}[5] HTTP Headers${reset}"
echo -e "${red}[0] Back${reset}"
read -p "Select: " opt

case $opt in
1) read -p "Domain: " d; loading; whois $d ;;
2) read -p "IP: " ip; loading; curl ipinfo.io/$ip ;;
3) read -p "Domain: " d; loading; dig any $d ;;
4) read -p "IP: " ip; loading; dig -x $ip ;;
5) read -p "URL: " u; loading; curl -I $u ;;
0) main_menu ;;
*) echo -e "${red}Invalid${reset}" ;;
esac

read -p "Press Enter..."
main_menu
}

# WEBSITE ANALYSIS
web_menu() {
banner
echo -e "${cyan}Website Analysis${reset}"
echo -e "${yellow}[1] Robots.txt${reset}"
echo -e "${yellow}[2] Sitemap.xml${reset}"
echo -e "${yellow}[3] Detect Server Info${reset}"
echo -e "${yellow}[4] Redirect Check${reset}"
echo -e "${red}[0] Back${reset}"
read -p "Select: " opt

case $opt in
1) read -p "URL: " u; loading; curl $u/robots.txt ;;
2) read -p "URL: " u; loading; curl $u/sitemap.xml ;;
3) read -p "URL: " u; loading; curl -I $u ;;
4) read -p "URL: " u; loading; curl -L -I $u ;;
0) main_menu ;;
*) echo -e "${red}Invalid${reset}" ;;
esac

read -p "Press Enter..."
main_menu
}

# DORK GENERATOR
dork_menu() {
banner
echo -e "${cyan}Google Dork Generator${reset}"
echo -e "${yellow}[1] Admin Page${reset}"
echo -e "${yellow}[2] Login Page${reset}"
echo -e "${yellow}[3] Open Directory${reset}"
echo -e "${yellow}[4] Exposed Files${reset}"
echo -e "${yellow}[5] GitHub Leaks${reset}"
echo -e "${yellow}[6] Custom Dork${reset}"
echo -e "${red}[0] Back${reset}"
read -p "Select: " opt

case $opt in
1) read -p "Site: " s; echo "site:$s inurl:admin" ;;
2) read -p "Site: " s; echo "site:$s inurl:login" ;;
3) echo "intitle:index.of" ;;
4) read -p "Site: " s; echo "site:$s filetype:sql | filetype:env" ;;
5) read -p "Keyword: " k; echo "site:github.com $k password" ;;
6) read -p "Enter keyword: " k; echo "intext:$k" ;;
0) main_menu ;;
*) echo -e "${red}Invalid${reset}" ;;
esac

read -p "Press Enter..."
main_menu
}

# NETWORK TOOLS
net_menu() {
banner
echo -e "${cyan}Network Tools${reset}"
echo -e "${yellow}[1] Ping${reset}"
echo -e "${yellow}[2] Traceroute${reset}"
echo -e "${yellow}[3] DNS Speed Test${reset}"
echo -e "${red}[0] Back${reset}"
read -p "Select: " opt

case $opt in
1) read -p "Host: " h; ping -c 4 $h ;;
2) read -p "Host: " h; traceroute $h ;;
3) echo "Testing Google DNS..."; ping -c 4 8.8.8.8 ;;
0) main_menu ;;
*) echo -e "${red}Invalid${reset}" ;;
esac

read -p "Press Enter..."
main_menu
}

# QUICK RECON
recon_menu() {
banner
echo -e "${cyan}Quick Recon (All-in-One)${reset}"
read -p "Enter domain: " d

loading
echo -e "${green}--- WHOIS ---${reset}"
whois $d | head -n 20

echo -e "${green}--- DNS ---${reset}"
dig $d +short

echo -e "${green}--- HEADERS ---${reset}"
curl -I $d

read -p "Press Enter..."
main_menu
}

# LEARNING
learn_menu() {
banner
echo -e "${green}Ethical Rules:${reset}"
echo "• Only test your own or permitted targets"
echo "• OSINT = public information only"
echo "• Respect privacy & laws"
echo ""
echo -e "${yellow}Learn platforms:${reset}"
echo "• TryHackMe"
echo "• Hack The Box"
echo ""
read -p "Press Enter..."
main_menu
}

# START
deps
main_menu