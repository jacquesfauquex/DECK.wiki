# parse()

## signature

```unsigned int newoffset parse(&dúobytechain, baseoffset, dúobytechainlength, lastdatasettag, keyprefix, &hashmap, &error)```

## detalles de computo de fin de dataset

- dúobytechainlength, lastdatasettag con valor 0xFFFFFFFF tiene por consecuencia natural que sean ignorados. 

- Cuando ambos tienen valor inferior a max unsigned int, la validación de cualquiera de las dos condiciones finaliza el parseo del dataset.

- el metodo lee los atributos sucesivamente hasta encontrar un tag > lastdatasettag o hasta superar dúobytechainlength - 4. Menos 4 porque otro atributo más requiere por lo menos 4 duóbytes (tag + vr + length). Es necesaria esta sustracción para que le lectura del tag siguiente, necesaria para el while, no se haga por fuera del espacio de data cuando se llega al fin del parseo.

## lógica de parseo

El parseo de primer nivel se interumpe cuando se encuentra item length, lastdatasettag, IZ o SZ

El attributo SQ tiene tratamiento especifico. Una vez evacuados los dos casos que encuentren SQ vacía, arranca el loop de items

Una vez evacuados los dos casos que encuentren el item vacío, arranca la recursion de parseo de dataset

```
dataset
|
+------------+------------+-------+-------+
|            |            |       |       |
attr vl      attr vll     SQ      IZ      SZ
                          |
+--------------+----------+
|              |          |
0 length       SZ         item loop
                          |
+--------------+----------+
|              |          |
0 length       IZ         dataset
```

## pseudo código

```
unsigned int newoffset parse(&dúobytechain, baseoffset, dúobytechainlength, lastdatasettag, keyprefix, &hashmap, &error){
currentoffset = baseoffset
itemmaxattroffset = baseoffset + itemlength - 4
tag = data[currentoffset] + (data[currentoffset+1] << 16)
while (( currentoffset <= itemmaxattroffset ) && ( tag <= lastdatasettag ))
    vr = data[currentoffset + 2]
    vl = data[currentoffset + 3]

    switch (vr)
	case 0x5341: //AS 4 chars (one value only)
	case 0x4144: //DA 8 chars (one value only)
    	case 0x4541: //AE variable length (eventually ended with 0x20)
	case 0x5444: //DT variable length (eventually ended with 0x20)
	case 0x4d54: //TM variable length (eventually ended with 0x20)
	case 0x5343: //CS variable length (eventually ended with 0x20)
	case 0x4853: //SH variable length (eventually ended with 0x20) charset - CR (0D) LF (0A) TAB (09) FF (0B)
	case 0x4f4c: //LO variable length (eventually ended with 0x20) charset + CR (0D) LF (0A) TAB (09) FF (0B)
	case 0x544c: //LT variable length (eventually ended with 0x20) charset + CR (0D) LF (0A) TAB (09) FF (0B)
	case 0x5453: //ST variable length (eventually ended with 0x20) charset + CR (0D) LF (0A) TAB (09) FF (0B)
	case 0x4e50: //PN variable length (eventually ended with 0x20) charset
	case 0x5349: //IS variable length (eventually ended with 0x20)
	case 0x5344: //DS variable length (eventually ended with 0x20)
	case 0x4C53: //SL Signed Long
	case 0x4C55: //UL Unsigned Long
	case 0x5353: //SS Signed Short
	case 0x5355: //US Unsigned Short
	case 0x4C46: //FL Float
	case 0x4446: //DL Double
	case 0x5441: //AT hexBinary 4 bytes
	    hashmap.set (dúobytechain:currentoffset+4:vl/2) forkey concat(keyprefix,tag,vr)];
	    currentoffset+=4+vl/2
            tag = dúobytechain[currentoffset] + (dúobytechain[currentoffset+1] << 16)
	    break;

	case 0x4955: //UI eventual padding 0x00 cuidado con end C string ! (opción to optimize rep....)
	    hashmap.set (dúobytechain:currentoffset+4:vl/2) forkey concat(keyprefix,tag,vr)];
	    currentoffset+=4+vl/2
            tag = dúobytechain[currentoffset] + (dúobytechain[currentoffset+1] << 16)
            break;

	case 0x4355: //UC
	case 0x5455: //UT contains one or more paragraphs and Control Characters, CR, LF, FF, and ESC.
	             //may be padded with trailing spaces, which may be ignored, but leading spaces are considered to be significant.
	             //Data Elements with this VR shall not be multi-valued 
	             //and therefore character code 5CH (the BACKSLASH "\" in ISO-IR 6) may be used.
	case 0x5255: //UR (URI/URL) always UTF-8
	case 0x5653: //Signed 64-bit Very Long
	case 0x5655: //Unsigned 64-bit Very Long
	case 0x424F: //OB
                     // An octet-stream where the encoding of the contents is specified by the negotiated Transfer Syntax. 
                     // OB is a VR that is insensitive to byte ordering 
                     // see Section 7.3
                     // The octet-stream shall be padded with a single trailing NULL byte value (00H) when necessary
	case 0x444F: //OD
                     // A stream of 64-bit IEEE 754:1985 floating point words. 
                     // OD is a VR that requires byte swapping within each 64-bit word when changing byte ordering 
                     // see Section 7.3
	case 0x464F: //OF
	             // A stream of 32-bit IEEE 754:1985 floating point words. 
                     // OF is a VR that requires byte swapping within each 32-bit word when changing byte ordering
                     // see Section 7.3
	case 0x4C4F: //OL
	             // A stream of 32-bit words where the encoding of the contents is specified by the negotiated Transfer Syntax.
                     // OL is a VR that requires byte swapping within each word when changing byte ordering
                     // see Section 7.3
	case 0x564F: //OV
	             // A stream of 64-bit words where the encoding of the contents is specified by the negotiated Transfer Syntax.   
                     // OV is a VR that requires byte swapping within each word when changing byte ordering
                     // see Section 7.3
	case 0x574F: //OW
                     // A stream of 16-bit words where the encoding of the contents is specified by the negotiated Transfer Syntax. 
                     // OW is a VR that requires byte swapping within each word when changing byte ordering 
                     // see Section 7.3
	case 0x4E55: //UN
                     // undefined
	    unsigned int vll = dúobytechain[currentoffset+4] + ( dúobytechain[currentoffset+5] << 16 )
	    hashmap.set (dúobytechain:currentoffset + 6:vll) forkey concat(keyprefix,tag,vr)];
            currentoffset+=6+(vll/2);
            tag = dúobytechain[currentoffset] + (dúobytechain[currentoffset+1] << 16)
            break;
            
	case 0x5153: //SQ
	    unsigned int itemcounter=1;
	    keypSQprefix=concat(keyprefix,tag)
	    uint32 vll = data[currentoffset+4] + ( data[currentoffset+5] << 16 )
	    hashmap.set concat(tag,'SQ',00FFFFFFFF) forkey concat(keyprefix,tag,vr)];
	    currentoffset+=6
            tag = data[currentoffset] + (data[currentoffset+1] << 16)
            if (vll==0x0) //empty defined SQ length sequence
	    	hashmap.set FFFEE0DD00000000 forkey concat(keySQprefix,FFFEE0DD00000000SZ)];






	    else 
		if ( tag==0xe0ddfffe )//SQ undefined length without contents
		    hashmap.set FFFEE0DD00000000 forkey concat(keySQprefix,FFFEE0DD00000000SZ)];
		    currentoffset+=4
                    if (currentoffset < itemmaxattroffset) tag = data[currentoffset] + (data[currentoffset+1] << 16)
                    break;
		else
		    //sequence with one or more item(s)
		    while (tag==0xe000fffe) //itemstart (si no, será end tag o atributo siguiente del nivel superior)
			rocksdb set FFFEE000FFFFFFFF forkey concat(keySQprefix,itemnumber,00000000IQ)
                	unsigned int itemlength=data[currentoffset+2]+(data[currentoffset+3]<<16)
			currentoffset+=4
			if (itemlength==0)
			    rocksdb set FFFEE00D00000000 forkey concat(keySQprefix,itemnumber,FFFEE00DIZ)]
		        else
		            if ( tag==0xe00dfffe )//SQ undefined length without contents
//call to recursion
                            else
                                 currentOffset+=4
		            hashmap.set FFFEE00D00000000 forkey concat(keySQprefix,itemnumber,FFFEE00DIZ)];
	                    itemcount++
                            if (currentoffset < itemmaxattroffset) tag = data[currentoffset] + (data[currentoffset+1] << 16)
		    hashmap.set FFFEE0DD00000000 forkey concat(keySQprefix,FFFEE0DD00000000SZ)];
}
```
