# LDAC format


## ldac header
* [pack_frame_header_ldac()](https://android.googlesource.com/platform/external/libldac/+/94704431a4da8fbf32cb7c2f964d7aeb140300b9/src/pack_ldac.c#50) 
* header : 3bytes

```
8 LDAC_SYNCWORD
3 LDAC_SAMPLERATE
2 LDAC_CHCONFIG2
9 LDAC_FRAMELEN2
2 LDAC_FRAMESTAT

Example
(8 10101010)
(3 001)
(2 10)
(9 001101010)
(2 00)
```

## ldac audio block

* [pack_audio_block_ldac()](https://android.googlesource.com/platform/external/libldac/+/94704431a4da8fbf32cb7c2f964d7aeb140300b9/src/pack_ldac.c#363)

```
MONO, DUAL
[band_info][gradient][scale_factor][spectrum][residual]

STEREO
[band_info][gradient][scale_factor][spectrum][residual][scale_factor][spectrum][residual]
```

```
band_info 5bits
 LDAC_NBANDBITS         4bits
 LDAC_FLAGBITS          1bits

Example
(4 1000)
(1 0)
```

```
gradient 29bits or 17bits

MODE0
 LDAC_GRADMODEBITS 2
 LDAC_GRADQU0BITS  6
 LDAC_GRADQU0BITS  6
 LDAC_GRADOSBITS   5
 LDAC_GRADOSBITS   5
 LDAC_NADJQUBITS   5

MODE1
 LDAC_GRADMODEBITS 2
 LDAC_GRADQU1BITS  5
 LDAC_GRADOSBITS   5
 LDAC_NADJQUBITS   5

Example
(2 00)
(6 001110)
(6 011001)
(5 01110)
(5 11111)
(5 00010)
```

```
scale_factor_0

LDAC_SFCBLENBITS
LDAC_IDSFBITS
LDAC_SFCWTBLBITS
p_ac->sfc_bitlen
hc_len_ldac(p_hcsf->p_tbl+dif) ?*nqu

Example
(1 0)
(2 01)
(5 10010)
(3 101)
(4 0000)
(2 10)
(4 0000)
(5 00110)
(6 001111)
(7 0010011)
(6 001110)
(5 00101)
(4 0001)
(2 11)
(2 11)
(2 01)
(2 01)
(2 10)
(2 10)
(2 11)
(2 01)
(2 01)
(2 10)
(2 01)
(2 01)
(2 01)
(2 11)
(2 01)
```

```
scale_factor1

LDAC_SFCBLENBITS ?
LDAC_IDSFBITS ?*nqu

or

LDAC_SFCBLENBITS ?
LDAC_IDSFBITS ?
LDAC_SFCWTBLBITS ?
p_ac->sfc_bitlen ?*nqu
```

```
scale_factor_2

LDAC_SFCBLENBITS
hc_len_ldac(p_hcsf->p_tbl+dif) ?*nqu
```

```
scale_factor  variable length (about 100-160 bits)

[sfc_mode][scale_factor0]
[sfc_mode][scale_factor1]
[sfc_mode][scale_factor2]
```


## ldac raw data frame

* [pack_raw_data_frame_ldac()](https://android.googlesource.com/platform/external/libldac/+/94704431a4da8fbf32cb7c2f964d7aeb140300b9/src/pack_ldac.c#422)
* frame : 23-165 bytes (in BT) . frame length は p_cfg->frame_length に設定されてる。
* audio block num per frame : 1 : MONO/STEREO, 2 : DUAL

```
MONO
[audio block][alignment]

STEREO
[audio block][alignment]

DUAL
[audio block][audio block][alignment]
```

* フレームサイズは下記テーブルで決まる。


```
/* The structure for the configuration of LDAC. */
typedef struct _st_ldacbt_config
{
    int id;
    int nfrm_in_pkt; /* number of ldac frame in packet */
    int frmlen;      /* ldac frame length */
    int frmlen_1ch;  /* ldac frame length per channel */
} LDACBT_CONFIG, * P_LDACBT_CONFIG;
```
```
DECLFUNC const LDACBT_CONFIG tbl_ldacbt_config[] = {
/*
 *   index          , NFRM , LDAC  , FRM
 *                  , ---- ,  FRM  ,  LEN
 *                  , PCKT ,   LEN ,    /CH
 *                  ,      , [byte], [byte]
 */
    { LDACBT_2DH5_02,     2,    330,   165},
    { LDACBT_2DH5_03,     3,    220,   110},
    { LDACBT_2DH5_04,     4,    164,    82},
    { LDACBT_2DH5_05,     5,    132,    66},
    { LDACBT_2DH5_06,     6,    110,    55},
    { LDACBT_2DH5_07,     7,     94,    47},
    { LDACBT_2DH5_08,     8,     82,    41},
    { LDACBT_2DH5_09,     9,     72,    36},
    { LDACBT_2DH5_10,    10,     66,    33},
    { LDACBT_2DH5_11,    11,     60,    30},
    { LDACBT_2DH5_12,    12,     54,    27},
    { LDACBT_2DH5_13,    13,     50,    25},
    { LDACBT_2DH5_14,    14,     46,    23},
};
```

## ldac packet

```
[header][frame]...[frame]
```
