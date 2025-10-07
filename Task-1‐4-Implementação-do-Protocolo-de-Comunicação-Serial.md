# Desenvolvimento dos comandos que seriam recebidos via terminal serial

```

void loop() {
    //Obtenha os comandos enviados pela serial 
    //e processe-os com a função processCommand
    
    if(Serial.available() > 0)
    {
      String command = Serial.readStringUntil('\n');
      command.trim();
      processCommand(command);
    }
    else
    {
      int ldrValue = ldrGetValue();

      if(ldrValue < threshold)
      {
        ledUpdate(max_led);
      }
      else
      {
        ledUpdate(0);  
      }
      processCommand("GET_LDR");
      delay(2000);
    }
}

```

### captura de instruções de comandos do teclado e do valor do ldr utilizando a função ldrGetValue()

# Desenvolvimento da função de processamento de comandos 

```
void processCommand(String command) 
{
    // compare o comando com os comandos possíveis e execute a ação correspondente

    int value = command.indexOf(" ");
    String comandoUser = command.substring(0, value);

    if(comandoUser == "SET_LED")
    {
      ledUpdate(command.substring(value).toInt());
    }
    else if(comandoUser == "GET_LED")
    {
      Serial.printf("RES GET_LED %d\n", ledValue);      
    }
    else if(comandoUser == "GET_LDR")
    {
      Serial.printf("RES GET_LDR %d\n", ldrGetValue());
    }
    else if(comandoUser == "SET_THRESHOLD")
    {
        int val = command.substring(value+1).toInt();

        if(val < 0) val = 0;

        if(val> 100) val = 100;

        threshold = val;

         Serial.printf("RES SET_THRESHOLD %d\n", threshold);
    }
    else if(comandoUser == "GET_THRESHOLD"){
       Serial.printf("RES GET_THRESHOLD %d\n", threshold);
    }
    else{
      Serial.printf("ERR Unknown command\n");
    }
}
```

### captura do comando digitado pelo usuario via terminal serial e execução do get ou set correspondente ao que foi pedido na descrição da tarefa


```
void ledUpdate(int valor)
{
    // Valor deve convertar o valor recebido pelo comando SET_LED para 0 e 255
    // Normalize o valor do LED antes de enviar para a porta correspondente

    int valorNormalizado = valor%256;
    digitalWrite(ledPin, valorNormalizado);
    ledValue = valorNormalizado;
}
```

### normalização dos valores do led
