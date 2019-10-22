--To check if ssh key was generated before.

cd %userprofile%/.ssh

--To generate the ssh key
ssh-keygen -t rsa -C "joye_g_zhou@manulife.com"

--List out all of the files
ls -la

--Open id_rsa.pub
cat id_rsa.pub
