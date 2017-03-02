


# ldac format

## ldac header
* [pack_frame_header_ldac()](https://android.googlesource.com/platform/external/libldac/+/94704431a4da8fbf32cb7c2f964d7aeb140300b9/src/pack_ldac.c#50) 
* header : 3bytes

```
8 LDAC_SYNCWORD
3 LDAC_SAMPLERATE
2 LDAC_CHCONFIG2
9 LDAC_FRAMELEN2
2 LDAC_FRAMESTART
```

## ldac audio block

* [pack_audio_block_ldac()](https://android.googlesource.com/platform/external/libldac/+/94704431a4da8fbf32cb7c2f964d7aeb140300b9/src/pack_ldac.c#363)

T.B.D.

## ldac raw data frame

* [pack_raw_data_frame_ldac()](https://android.googlesource.com/platform/external/libldac/+/94704431a4da8fbf32cb7c2f964d7aeb140300b9/src/pack_ldac.c#422)
* audio blocks : MONO:1, DUAL_CHANNEL:2, STEREO:1

```
/* channel_config_index.
 * Supported value are below.
 */
#define LDAC_CCI_MONO         0 /* MONO */
#define LDAC_CCI_DUAL_CHANNEL 1 /* DUAL CHANNEL */
#define LDAC_CCI_STEREO       2 /* STEREO */
```
```
DECLFUNC const char gaa_block_setting_ldac[LDAC_NCHCONFIGID][LDAC_MAXNCH+2]=
{
    {LDAC_CHANNEL_1CH, 1, LDAC_BLKID_MONO},
    {LDAC_CHANNEL_2CH, 2, LDAC_BLKID_MONO, LDAC_BLKID_MONO},
    {LDAC_CHANNEL_2CH, 1, LDAC_BLKID_STEREO},
    {0, 0, 0},
};
```

* frame_length : p_cfg->frame_length 

```
[audio block] ... [audio block] [alignment]
total frame length : frame_length [bytes]
```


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
