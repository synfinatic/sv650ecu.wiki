```c
/*
 *  2c c8 80 08 40 00 00 44 [10ms] CRC OK
 *  2c c0 00 00 00 00 00 14 [9ms] CRC OK
 *  2c c8 80 00 00 00 00 8c [10ms] CRC OK 
 *
 *  Dealer Mode:
 *  2c da 80 08 40 00 00 32 [10ms] CRC OK
 *  DA = 11011010
 *  80 = 10000000
 *  08 = 00001000
 *  04 = 00000100
 *
 *  2c da 80 08 40 00 00 32 [10ms] CRC OK
 *
 */

/*
Message Decode: 

temp is 10 bits (0-1023), all of byte 0 and top two of byte 1
ecm_serial_byte[0] = temp >> 2
ecm_serial_byte[1].7 = temp.1
ecm_serial_byte[1].6 = temp.0

ecm_serial_byte[1].5 = C43 'Undefined for SV650
ecm_serial_byte[1].4 = dealer_mode
ecm_serial_byte[1].2 = Adj_TPS_1
ecm_serial_byte[1].1 = Adj_TPS_0
ecm_serial_byte[1].0 = C42_IG_Switch

ecm_serial_byte[2].7 = C41_FP_Relay
ecm_serial_byte[2].4 = C33_FI_2
ecm_serial_byte[2].3 = C32_FI_1
ecm_serial_byte[2].2 = C31_GPS
ecm_serial_byte[2].1 = C25_IG_Coil_2
ecm_serial_byte[2].0 = C24_IG_Coil_1

ecm_serial_byte[3].7 = C23_TOS
ecm_serial_byte[3].6 = C22_CAM 'Not used on SV650
ecm_serial_byte[3].5 = C21_IATS
ecm_serial_byte[3].4 = C15_ECTS
ecm_serial_byte[3].3 = C14_TPS
ecm_serial_byte[3].2 = C13_IAP
ecm_serial_byte[3].1 = C12_CKP
ecm_serial_byte[3].0 = C11 'Undefined for SV650


ecm_serial_byte[4].7 = C49_PAIR
ecm_serial_byte[4].6 = C29_STPS
ecm_serial_byte[4].5 = C28_STVA
ecm_serial_byte[4].3 = C44 'Undefined for SV650

ecm_serial_byte[5] = 0 // unused
ecm_serial_byte[6] = 0 // unused

ecm_serial_byte[7] = CRC

 */
```
