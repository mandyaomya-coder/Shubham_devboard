FROM dhi.io/golang:1.26-alpine3.24-dev AS build

WORKDIR /src
COPY . .
RUN go mod download \
    && CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/devboard-backend .

FROM dhi.io/golang:1.26-alpine3.24
COPY --from=build /out/devboard-backend /devboard-backend
EXPOSE 8080
ENTRYPOINT ["/devboard-backend"]