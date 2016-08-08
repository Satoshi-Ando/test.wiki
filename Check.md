①Proxy設定(/etc/profile)

MY_PROXY_URL="http://172.29.43.243:8080/"
HTTP_PROXY=$MY_PROXY_URL
HTTPS_PROXY=$MY_PROXY_URL
FTP_PROXY=$MY_PROXY_URL
http_proxy=$MY_PROXY_URL
https_proxy=$MY_PROXY_URL
ftp_proxy=$MY_PROXY_URL
export HTTP_PROXY HTTPS_PROXY FTP_PROXY http_proxy https_proxy ftp_proxy



# source /etc/profile


②git のインストール

# yum install git

# git init


③devstackの入手

# git clone https://github.com/openstack-dev/devstack



④volume追加

# mkdir /mnt/vol
# mkfs.ext4 /dev/vdb
# mount /dev/vdb /mnt/vol/




# adduser stack
# passwd stack
Changing password for user stack.
New password: 
passwd: all authentication tokens updated successfully.
# echo "stack ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
