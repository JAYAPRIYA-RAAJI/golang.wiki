Step 1:Have to install VS code in your system 

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/7f983ebb-af9c-4640-a819-2fcb7fc2bb3c)

Step 2:Install Golang and check the version 

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/ba3483d0-6e79-49e7-b251-c008b60c5377)

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/8f43bff2-6718-4ce9-b04c-98fc2124c75d)


Step 3:Install Go extension in VS code

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/1933d21f-0520-42f7-9b46-513511bb03b3)

 Step 4:Install Docker desktop 

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/e2e97a78-477c-4652-a2a4-4ada99fd0b54)

Step 5:Install Postman

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/343867f4-afd8-441d-80a8-ec52e365df8f)

----------------------------------------------------------------------------------------------------------------
GOLANG MICROSERVICES

Creating the End points and displaying the messages:

CMD : //go mod init hellogohttp/m/v2

package main

import (
	"fmt"
	"log"
	"net/http"
)

CODE: 

func main() {
	http.HandleFunc(" / ", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Helloworld")
	})

	http.HandleFunc("/name", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Jayapriya")
	})

	http.HandleFunc("/regnumber", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "7376211CS170")
	})

	http.HandleFunc("/department", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "computer science")
	})

	http.HandleFunc("/color", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "black")
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/helloworld\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/09302714-2f9c-420f-99e6-b69ea9ade474)

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/914d5c8c-df6a-4c94-98ef-69cd8fee14b3)

//commands

PS C:\Users\jayap\Downloads\golang> cd Code
PS C:\Users\jayap\Downloads\golang\Code> cd http.server
PS C:\Users\jayap\Downloads\golang\Code\http.server> go mod init hellogohttp/m/v2
PS C:\Users\jayap\Downloads\golang\Code\http.server> go run main,go
malformed import path "main,go": invalid char ','
PS C:\Users\jayap\Downloads\golang\Code\http.server> go run main.go
Server running (port=8080), route: http://localhost:8080/helloworld

POSTMAN:

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/95b54236-cbc4-4aa6-aea9-3a60e2a55d59)

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/79177f47-869d-4342-b3c0-81ff6aff886a)

DOCKER:

CMD:
docker version

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/ed13227c-2d10-4e65-a1b8-0f29e882b2dd)

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/92d064fd-3605-4d45-9cf2-df8c94f02e5e)

CMD:

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/fd3e2799-ba47-4ff0-b402-d0bac0b50157)

C:\Users\jayap>docker images
REPOSITORY   TAG       IMAGE ID   CREATED   SIZE

C:\Users\jayap>docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES

PULLING THE IMAGES IN DOCKER

docker pull nginx 

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/31e8b9b3-6d35-4c54-83b2-60a8039d287f)

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/e8f12b75-da6a-4c30-9fb7-18481855a70f)

CREATING CONTAINER:

docker run -idt nginx

docker ps

flags: -idt
i = interactive
d = detach(Running in background)
t = teletypewriting

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/367d243f-385a-4295-bae6-9603dbf90960)

CREATING DOCKER IMAGE:

docker file:

# Create build stage based on buster image
FROM golang:1.16-buster AS builder

# Create working directory under /app
WORKDIR /app

# Copy over all go config (go.mod, go.sum etc.)
COPY go.* ./

# Install any required modules
RUN go mod download

# Copy over Go source code
COPY *.go ./

# Run the Go build and output binary under hello_go_http
RUN go build -o /hello_go_http

# Make sure to expose the port the HTTP server is using
EXPOSE 8080

# Run the app binary when we run the container
ENTRYPOINT ["/hello_go_http"]
---------------------
cmd: docker build . -t jayapriya28/7376211cs170

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/22682da2-3bd3-497f-bff7-f8237972dca8)

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/c19fe149-f601-4c5c-bc68-a4e7bee166d4)

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/2fc79f18-ce8a-4a9b-b15f-e7ef51097a53)

Reduce the size using multistage

cmd: docker build . -t jayapriya28/7376211cs170-multistage

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/84bf9402-f833-4048-90b9-0d4c3abc5e3f)

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/dded1a3e-b038-44af-8d7d-adf94499b774)

Pushing images in docker hub:

cmd:
docker images
docker login
Authenticating with existing credentials...
Login Succeeded
PS C:\Users\jayap\Downloads\golang\Code\http.server> docker push jayapriya28/7376211cs170-multistage
Using default tag: latest
The push refers to repository [docker.io/jayapriya28/7376211cs170-multistage]
b3c8ad0c30db: Pushed
91f7bcfdfda8: Pushed
05ef21d76315: Pushed
latest: digest: sha256:918d542e42b08abee48d09cdd505d1fbf4f5cc3fc524334d217e068161278d11 size: 949

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/aa3a787f-d818-44b2-9e87-8c271aa242b4)

In docker hub:

![image](https://github.com/JAYAPRIYA-RAAJI/golang/assets/140185255/2d8aad70-e2b5-478b-8ce3-c7bf89e20af4)

