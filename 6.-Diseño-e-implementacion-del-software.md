# Otros codigos o plataformas
APP INVENTOR
![image](https://github.com/DiegoZea0412/Comedor_para_mascotas/assets/144504347/4ede623d-87ad-4c34-931c-74fd1a1f061a)
![image](https://github.com/DiegoZea0412/Comedor_para_mascotas/assets/144504347/cea5ddd2-f9c3-4e3f-ac5b-91d0d0c61489)
# Codigo 
        
    # import usocket as socket
    import socket
    import time
    import machine

    # Agregar nport de donde está el servidor TCP, en el ejemplo: 3000
    serverAddressPort = socket.getaddrinfo('0.0.0.0', 3000)[0][-1]
    # Cantidad de bytes a recibir
    bufferSize  = 128

    # Descomentar si el esp32 será una estación
    # from wifiSTA import connectSTA as connect

    # Descomentar si el esp32 estará en modo de acceso AP
    from WifiAP import apConfig as connect

    # poner acá el nombre de red ssid y password para conectarse
    connect("RedEsp-32", "Caoz0112")

    # Esta función es de ejemplo,
    # Lo que se plantea acá es saber qué hacer con el dato recibido
    # En el ejemplo solo se está imprimiendo por terminal
    servo_pin = machine.Pin(16, machine.Pin.OUT)
    servo_pwm = machine.PWM(servo_pin, freq=50)
    def servo_ON():
        servo_pwm.duty(29)
        time.sleep(2)
        servo_pwm.duty(0)
        time.sleep(1)
        servo_pwm.duty(100)
        time.sleep(2)
        servo_pwm.duty(0)
        
        
    def exec(data):
        print(data)
        if data == b'A':
            return servo_ON()
        
        

    sk = socket.socket()
    sk.bind(serverAddressPort)
    sk.listen(1)
    print("Listening on: ", serverAddressPort)

    while True:
        conn, addr = sk.accept()
        while True:
            data = conn.recv(bufferSize)
            # Si dato fue recibido, se decide que hacer con el.
            if data:
                exec(data)
                # Con la siguiente instruccion se pueden enviar datos al
                # dispositivo conectado
                conn.sendall("ok")
                # conn.send("ok")
        conn.close()
        
        while True:
            
            exec(data)

        