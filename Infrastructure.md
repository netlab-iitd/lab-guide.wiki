#  Lab Server and Computing Resources

## Available Resources
* We have two dedicated servers:
  - DNS name: tejas.cse.iitd.ac.in
  - DNS name: prithvi.cse.iitd.ac.in (also has a GPU)

* You can also use [baadalvm](https://baadal.iitd.ac.in/baadal) if you need a virtual machine. For heavy ML workloads, use the [HPC cluster](https://supercomputing.iitd.ac.in/)


## Accessing the Lab Server

To gain access to the lab server, follow these steps:

- **Request Access**: Contact Tarun to request access to the server.

- **SSH Login**: Once you receive your username, you can SSH into the server. If you're unfamiliar with SSH, refer to this [SSH tutorial](https://github.com/kodekloudhub/linux-basics-course/blob/master/docs/06-Security-and-File-Permissions/06-SSH-and-SCP.md).
For a password-less login, store your public key on the server and add the server login to your SSH config file.

- **Proxy Access**: 
The server is behind the IITD proxy. You can find the proxy login script (courtesy CSC) in the ```/public``` directory. Modify this script as needed. If you have suggestions for improving the script, feel free to discuss them with the team.

## Running Jupyter Notebooks
To run Jupyter notebooks on the server, use SSH with port forwarding. This allows you to access the notebooks through your local machine.

- Use SSH to forward a port from your local machine to the remote server. For example, to forward port 8888:
     ```bash
     ssh -L 8888:localhost:8888 username@remote_server_address
     ```
- Start Jupyter Notebook but specify a port (e.g., 8888) to avoid conflicts with other users:
     ```bash
     jupyter notebook --no-browser --port=8888
     ```
- Jupyter Notebook will provide a URL with a token. Copy this URL as you'll need it later.
- Open a web browser on your local machine and navigate to:
```
 http://localhost:8888
```

- Paste the token you copied earlier into the browser prompt to access your Jupyter Notebook.
