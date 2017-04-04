
LDAC encode

* Read PCM
* MDCT
* Quantize

# Read PCM
* 入力 API
* 出力 p_sfinfo->ap_ac[ich]->p_acsub->a_time

```
    if (format == LDAC_SMPL_FMT_S16) {
        for (ich = 0; ich < nchs; ich++) {
            p_time = p_sfinfo->ap_ac[ich]->p_acsub->a_time;
            for (isp = 0; isp < nsmpl; isp++) {
                p_time[isp] = p_time[nsmpl+isp];
            }
            byte_data_to_scalar_s16_ldac(pp_pcm[ich], p_time+nsmpl, nsmpl);
        }
    }
```

# MDCT
* 入力 　サンプリング周波数Fs[kHz]の時系列信号
* 出力　　Dc[kHz]からサンプリング周波数Fsの半分の周波数までのスペクトル

```
proc_mdct_core_ldac(p_ac->p_acsub->a_time, p_ac->p_acsub->a_spec, nlnn);

SCALAR a_time[LDAC_MAXLSU*LDAC_NFRAME];
SCALAR a_spec[LDAC_MAXLSU];

```

# Quantize
* 入力 スペクトル a_spec
* 出力 スペクトル a_qspec





