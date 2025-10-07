Welcome to the Hands-On-Linux wiki!



### Task 2

Título: Configuração e Carregamento Inicial do Driver SmartLamp
---
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b8c61e27-559e-491e-b0bb-200bcacdc836" />

Usei o comando `lsusb` para encontra o vendorid e productid

A blacklist é importante para que o drive padrao do esp nao seja carregado

Compilar o drive `make`, depois `sudo insmod probe_2025.ko`
Para ver se está funcionando `sudo dmesg -w`e para tirar `sudo rmmod probe_2025`

Feito por: Natanael Bezerra de Oliveiara **(nbo2001)**

---

## Título: Implementação da Escrita no Dispositivo via USB

<img width="1620" height="226" alt="image" src="https://github.com/user-attachments/assets/1fa132a2-5137-44dd-91fd-4b12bf9da50a" />


```cpp
static int usb_write_serial(char *cmd, int param) {
    int ret, actual_size;

    printk(KERN_INFO "SmartLamp: Enviando comando: %s %d\n", cmd, param);

    sprintf(usb_out_buffer,"%s %d\n", cmd, param);
    
    ret = usb_bulk_msg(smartlamp_device,                           // Dispositivo USB
                       usb_sndbulkpipe(smartlamp_device, usb_out), // Endpoint de saída
                       usb_out_buffer,                             // Buffer com os dados
                       strlen(usb_out_buffer),                     // Tamanho dos dados
                       &actual_size,                               // Retorna quantos bytes foram enviados
                       1000);                                      // Timeout (ms)

    if (ret) {
        printk(KERN_ERR "SmartLamp: Erro ao enviar comando USB (código %d)\n", ret);
        return -1;
    }

    printk(KERN_INFO "SmartLamp: Comando enviado com sucesso (%d bytes)\n", actual_size);
    return 0;
}
```

---

## Título: Implementação de Leitura Síncrona do Dispositivo

<img width="1914" height="449" alt="image" src="https://github.com/user-attachments/assets/9ced2dbc-cdbc-48f5-9744-1c7e8681b940" />

```cpp
static int usb_read_serial(void) {
    int ret, actual_size;
    int recv_size = 0;  // Quantidade de caracteres já recebidos em recv_line
    int i;

    printk(KERN_INFO "SmartLamp: Aguardando resposta do dispositivo...\n");

    while (recv_size < MAX_RECV_LINE - 1) {
        // Lê dados da porta serial (buffer USB)
        ret = usb_bulk_msg(smartlamp_device,
                           usb_rcvbulkpipe(smartlamp_device, usb_in),
                           usb_in_buffer,
                           usb_max_size,
                           &actual_size,
                           5000);  // timeout de 2 segundos

        if (ret) {
            printk(KERN_ERR "SmartLamp: Erro na leitura da porta serial (código %d)\n", ret);
            return -1;
        }

        // Copia byte a byte para recv_line
        for (i = 0; i < actual_size && recv_size < MAX_RECV_LINE - 1; i++) {
            recv_line[recv_size++] = usb_in_buffer[i];
            if (usb_in_buffer[i] == '\n') {
                recv_line[recv_size] = '\0'; // Finaliza string
                int value = -1;
                

                if (sscanf(recv_line, "RES %*s %d", &value) == 1) {
                    return value;
                } else {
                    printk(KERN_ERR "SmartLamp: Erro ao interpretar a linha: %s", recv_line);
                    return -1;
                }
            }
        }
    }

    // Se sair do loop sem '\n', houve overflow ou linha incompleta
    printk(KERN_ERR "SmartLamp: Linha muito longa ou incompleta\n");
    return -1;
}
```

Feito por: Natanael Bezerra de Oliveiara **(nbo2001)**