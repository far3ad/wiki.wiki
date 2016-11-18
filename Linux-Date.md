Force to update time:   
sudo sntp -s 24.56.178.140

'date -s "$(wget -q -O- time.nist.gov:13 | awk \'{print $2,$3}\' | grep -v "^ *$" | (read t; date "+%Y-%m-%d %H:%M:%S %Z" -d "$t +0000"))"'