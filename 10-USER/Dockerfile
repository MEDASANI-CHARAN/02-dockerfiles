FROM almalinux:9
RUN dnf install nginx -y
# CMD ["ping", "google.com"]
# ENTRYPOINT ["ping", "google.com"]
RUN useradd charan
USER charan
CMD ["sleep", "1000"]
# ENTRYPOINT ["ping"]
# CMD ["google.com"]