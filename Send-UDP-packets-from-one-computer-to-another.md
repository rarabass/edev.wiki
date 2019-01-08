M1 (receiver):
$: nc -u -l 5555

M2 (sender):
echo -n "test message"|nc -4u -w1 192.168.0.20 5555
