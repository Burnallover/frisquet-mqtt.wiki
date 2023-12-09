This arduino code is made for a heltec_wifi_lora_32_V3.
It will automatically create a sensor named "Payload frisquet" in Home assistant. 
 
# Requirement

1. Mosquitto broker installed and linked with Home assistant
2. user and password for mqtt 
3. IP of Mosquitto broker
4. SSID and password of the wifi

# how to retrieve the boiler id

to retrieve the boiler id you have to: 

1. put this code on the heltec_wifi_lora_32_V3


`#include <Arduino.h>`
`#include <RadioLib.h>`

`SX1262 radio = new Module(SS, DIO0, RST_LoRa, BUSY_LoRa); `

`void setup() {`
    `Serial.begin(115200);`
    `int state = radio.beginFSK();`
    `state = radio.setFrequency(868.96);`
    `state = radio.setBitRate(25.0);`
    `state = radio.setFrequencyDeviation(50.0);`
    `state = radio.setRxBandwidth(250.0);`
    `state = radio.setPreambleLength(4);`
    `int network_id[] = {0x12, 0x34, 0x45, 0x67};`
    `state = radio.setSyncWord(network_id, sizeof(network_id));`
`}`

`void loop() {`
    `byte byteArr[RADIOLIB_SX126X_MAX_PACKET_LENGTH];`
    `int state = radio.receive(byteArr, 0);`
    `if (state == RADIOLIB_ERR_NONE) {`
        `int len = radio.getPacketLength();`
        `Serial.printf("RECEIVED [%2d] : ", len);`
        `for (int i = 0; i < len; i++) `
            `Serial.printf("%02X ", byteArr[i]);`
        `Serial.println("");`
    `}`
`}`
