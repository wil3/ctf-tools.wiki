#Netcat 


##Server

    while true; do timeout 3 nc -l 31337; done

##Respond with page

    while true; do nc -l -p 80 -q 1 < somepage.html; done


##For CORS

    nc -l 80 <<EOF
    Access-Control-Allow-Origin: *
    EOF
