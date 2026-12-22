FROM almalinux:9
# RUN cd /tmp
# when we cd <folder-name> name it will not move inside directory, so that we use WORKDIR 
WORKDIR /tmp
RUN mkdir workdir-demo 
RUN mkdir /tmp/docker
RUN echo "current directory: ${PWD}"
# WORKDIR /tmp/workdir-demo
# RUN pwd
# RUN echo "Hello, I am in work dir" > hello.txt
CMD ["sleep", "1000"]