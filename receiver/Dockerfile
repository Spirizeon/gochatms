FROM golang:alpine
COPY . .
RUN go get github.com/rabbitmq/amqp091-go
RUN go build
CMD ["./receive"]
