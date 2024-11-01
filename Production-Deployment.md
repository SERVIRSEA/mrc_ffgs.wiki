# Deployment Instructions


**1. Update System Packages**
   ```
   sudo apt update && sudo apt upgrade -y
   ```
**2. Install Required Packages**
   ```
   sudo apt install python3 python3-pip python3-venv git
   ```

**3. Clone the GitHub repository and setup the backend**

Follow the documentation of the **Setup and Installation** Guide https://github.com/SERVIRSEA/mrc_ffgs/wiki/Setup-and-Installation.

**4. Activate the virtual environment and install gunicorn**
```
pip install gunicorn
```
**5. Install Supervisor and Nginx**
```
sudo apt install supervisor nginx
```

**6. Create Supervisor Configuration File**
```
sudo nano /etc/supervisor/conf.d/ffgs.conf
```
Example Configuration File:
```
[program:ffgs]
command = <path_of_the_environment>/medash_env/bin/gunicorn ffgs.wsgi:application -b 127.0.0.1:8000 -w 3
directory = <path_of_the_project_dir> # e.g., /home/ubuntu/backend/ffgs
user=ubuntu # username who owns this dir
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
redirect_stderr=true
stdout_logfile=/var/log/supervisor/ffgs.log # log file
stderr_logfile=/var/log/supervisor/ffgs.err.log
environment=LANG=en_US.UTF-8,LC_ALL=en_US.UTF-8,DJANGO_SETTINGS_MODULE="ffgs.settings"
```
**7. Check and Run Supervisor**
```
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start ffgs
```

**8. Check the Status of Supervisor**
```
sudo supervisorctl status ffgs
```
**9. Configure Nginx**
```
# Create Nginx Configuration File
sudo nano /etc/nginx/sites-available/ffgs.com # use your own domain name

# Example Nginx Configuration File:

server {
    listen 80;
    server_name <ip_or_domain_name>;  

    location = /favicon.ico { access_log off; log_not_found off; }

    location / {
        proxy_pass http://127.0.0.1:8000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /static/ {
        alias /home/ubuntu/backend/static/; # path of the static dir
    }
}
```
**10. Remove the Default Config File**
```
sudo rm -r /etc/nginx/sites-available/default
sudo rm -r /etc/nginx/sites-enabled/default
```
**11. Create a Symbolic Link**
```
sudo ln -s /etc/nginx/sites-available/ffgs.com /etc/nginx/sites-enabled
```
**12. Test and Restart Nginx and Supervisor**
```
sudo nginx -t
sudo systemctl restart nginx
sudo supervisorctl restart ffgs
```
**13. Access the Backend**

You can now access the backend with your IP or domain.

**14. Generate Authorization Key in Admin to Secure the Backend API**
**Login to Admin Panel**
```
# Access the admin panel at:
http://127.0.0.1:8000/admin (if set up on local PC)
http://<server_ip_or_domain>/admin (if set up on server)

# Generate Key
Click on Key, select the user from the dropdown, provide the key name, and save.
It will automatically generate the key. You can use this key to secure your API requests.
```
