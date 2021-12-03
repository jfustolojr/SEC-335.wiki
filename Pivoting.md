Pivoting involves manipulating a vulnerable machine to attack/connect to other machines. This can help with restrictive firewalls and masking your public IP.
## Pivoting via SSH Listener
A pivot can be performed by using a machine with open SSH access that can connect to a machine with restrictive SSH access.
1. Ensure the first machine has SSH and can be logged into.
    * This can be known login or the result of attacking the target and receiving/creating user credentials.
2. Set up an SSH listener using the first machine.
    * Using the following command will establish a connection to the first machine and bind a tunnel to the second machine:

```ssh -N -L <LOCAL_PORT>:<TARGET_IP>:22 <USER>@<EXPLOITED_IP>```
    
```LOCAL_PORT``` - A random, dynamic port that you will connect to later.

```TARGET_IP``` - The IP of the second machine; the one you are actively attempting to attack.

```USER``` - The username you discovered/created in the first machine. After running the command, enter this user's password.

```EXPLOITED_IP``` - The IP of the first machine.

3. Connect to the listener via SSH to your local address.
    * Using the following command will open a connection to the tunnel and, therefore, the second machine.

```ssh <USER>@127.0.0.1 -p <LOCAL_PORT>```

```USER``` - The username of a target on the second machine, this should be post-exploitation and attempting to gain an interactive shell.

```LOCAL_PORT``` - The port you configured in step 2.

### Using AWS and FoxyProxy to mask a public IP
In class, we created a basic AWS server to function as a public IP masker. No special configuration is necessary, as long as you can SSH into the server.

1. Install FoxyProxy on Firefox or some other proxy service via your preferred browser.
2. Configure a new proxy, using a SOCKS5 proxy, to listen on the local host (127.0.0.1) to a random, dynamic port.
3. Turn on the proxy.
4. SSH to the AWS server with the ```-d``` flag to specify the port you just configured.

These steps will obfuscate your IP. This can be verified with api.ipify.org.