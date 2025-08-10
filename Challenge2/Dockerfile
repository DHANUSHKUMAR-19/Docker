FROM fedora

RUN dnf -y install httpd

ADD website.tar.gz /var/www/html/

CMD ["-D","FOREGROUND"]

ENTRYPOINT [ "/usr/sbin/httpd" ]

EXPOSE 80