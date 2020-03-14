
***
## Last known working configuration on Ubuntu 16.04
***
###########################################<br>
### Add this in officeonline-install.cfg file:

#### set_online_regex='collabora/code-4.2'
#### lo_src_branch='distro/collabora/cp-6.2'
#### lo_src_tag='cp-6.2-5'
#### lool_src_branch='distro/collabora/code-4.2.0-4'
#### lool_src_tag='CODE-4.2.0-4'
#### lool_configure_opts='--with-lokit-path=/opt/libreoffice/include --disable-werror'

###########################################<br>
If you need spell checking just install the packages like hunspell-en-us or hunspell-de-de (apt install hunspell-en-us hunspell-de-de) and restart the loolwsd service.<br>
URL to admin console is http://your.server.com/loleaflet/dist/admin/admin.html
