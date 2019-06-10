# Servidor 1

sudo apt-get install nfs-kernel-server

sudo nano /etc/exports

` #SICARIO PASTA COMPARTILHADA`
` /var/www/html/sicario/storage/ticket 10.168.11.XX (rw,sync)`
` /var/www/html/sicario/storage/tutorial 10.168.11.XX (rw,sync)`
` /var/www/html/sicario/storage/files 10.168.11.XX (rw,sync)`

# Servidor 2

sudo mount -t 10.168.11.XX -t nfs 10.168.11.XX:/var/www/html/sicario/storage/files /var/www/html/sicario/storage/files