Use netcat as a server and keep it running

while true; do timeout 3 nc -l 31337; done