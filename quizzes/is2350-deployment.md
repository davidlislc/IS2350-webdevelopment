# is2350-deployment

**1. Which commands update system packages, install mariadb-server, and enable/start the mariadb service on Rocky Linux?**

- A) sudo dnf upgrade -y, sudo dnf install mariadb-server -y, and sudo systemctl enable --now mariadb
- B) sudo apt update && sudo apt install mysql-server && sudo service mysql start
- C) sudo yum install mariadb && sudo chkconfig mariadb on
- D) sudo dnf install postgresql-server && sudo systemctl start postgresql

**2. Which command imports init.sql into my_database?**

- A) sudo mysql -u root -p my_database < IS2350-webdevelopment/jwt/init.sql
- B) sudo mysqlimport my_database IS2350-webdevelopment/jwt/init.sql
- C) mysqldump -u root my_database > init.sql
- D) psql -d my_database -f init.sql

**3. Which command installs Node.js on Rocky Linux?**

- A) sudo dnf install nodejs
- B) sudo dnf install node-lts-all
- C) sudo pacman -S nodejs
- D) sudo zypper in node

**4. Which npm command performs a clean, reproducible installation of only production dependencies?**

- A) npm ci --production
- B) npm install --dev
- C) npm audit fix --force
- D) npm update --global

**5. Which firewalld commands permanently open HTTP and HTTPS services and reload the firewall?**

- A) sudo firewall-cmd --permanent --add-service=http --add-service=https and sudo firewall-cmd --reload
- B) sudo ufw allow 80,443 && sudo ufw enable
- C) sudo iptables -F && sudo iptables-save
- D) sudo firewall-cmd --add-port=8080 --zone=drop

**6. Which environment variables are shown in the .env sample snippet?**

- A) PORT=5000 and NODE_ENV=production
- B) DB_PORT=3306 and NODE_ENV=development
- C) VITE_PORT=3000 and HOST=0.0.0.0
- D) API_PORT=8080 and DEBUG=true

**7. Which directory is created and populated for the Access Request Management REST API backend files?**

- A) /var/www/arm-backend
- B) /opt/access-request-api
- C) /srv/jwt-backend
- D) /usr/local/arm

**8. What is the file path of the systemd unit file created for the backend service?**

- A) /etc/systemd/system/arm-backend.service
- B) /lib/systemd/system/jwt-api.service
- C) /etc/init.d/arm-backend
- D) /run/systemd/system/backend.service

**9. Which sequence of systemctl commands reloads the daemon, enables arm-backend, starts it, and checks its status?**

- A) sudo systemctl daemon-reload, sudo systemctl enable arm-backend, sudo systemctl start arm-backend, and sudo systemctl status
- B) sudo systemctl reload-all, sudo systemctl boot arm-backend, and sudo systemctl logs
- C) sudo systemctl restart systemd, sudo systemctl mask arm-backend, and sudo systemctl is-enabled
- D) sudo systemctl stop arm-backend and sudo systemctl disable arm-backend

**10. Which commands build the Vite frontend and copy the built assets from dist/ to /var/www/frontend?**

- A) npm install, npm run build, sudo mkdir -p /var/www/frontend, and sudo cp -r dist/* /var/www/frontend
- B) npm run dev, sudo mkdir /var/www/html, and sudo mv build/* /var/www/html
- C) npx vite preview and sudo rsync -av src/ /var/www/frontend
- D) npm ci and sudo cp -r public/* /var/www/frontend

**11. What is the configuration file path for the Nginx reverse proxy setup?**

- A) /etc/nginx/conf.d/arm.conf
- B) /etc/nginx/sites-available/default
- C) /etc/nginx/nginx.conf.d/proxy.conf
- D) /var/www/nginx/arm.conf

**12. In /etc/nginx/conf.d/arm.conf, how is frontend SPA routing configured under location /?**

- A) try_files $uri$uri/ /index.html;
- B) return 404;
- C) proxy_pass http://127.0.0.1:3000;
- D) rewrite ^/(.*)$ /app.html break;

**13. Which commands test Nginx syntax/configuration, allow network connections for httpd via SELinux, and restart Nginx?**

- A) sudo nginx -t, sudo setsebool -P httpd_can_network_connect 1, and sudo systemctl restart nginx
- B) sudo nginx -s reload, sudo setenforce 0, and sudo service nginx stop
- C) sudo nginx -V, sudo getsebool -a, and sudo systemctl enable nginx
- D) sudo nginx -q, sudo firewall-cmd --panic-on, and sudo systemctl mask nginx

