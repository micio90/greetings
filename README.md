# Saludos en Go

Este paquete proporciona una forma simple de obtener saludos

## Instalacion
Ejecuta el siguiente comando para instalar el paquete:
```bash
go get -u https://github.com/micio90/greetings
```
## Uso
Aqui tienes un ejemplo de como utilizar el paquete

```go
package main

import (
	"fmt"
	"log"

	"github.com/micio_90/greetings"
)

func main() {

	log.SetPrefix("greetings: ")
	log.SetFlags(0)

	names := []string{"Alex", "Roel", "Juan"}
	messages, err := greetings.Hellos(names)
	//message, err := greetings.Hello("Pepe")
	if err != nil {
		log.Fatal(err)
	}

	for key, value := range messages {
		fmt.Printf("%s the message is: %v \n", key, value)
	}
	fmt.Println(messages)
}