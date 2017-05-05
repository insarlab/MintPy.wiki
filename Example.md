Here is some demo dataset for testing, just download and unzip it, and run the command below:   

    cd $PROJECT_NAME/PYSAR
    pysarApp.py $PROJECT_NAME.template

+ [Kuju Volcano with ALOS Asc Track 422 Frame 650](https://public.boxcloud.com/d/1/DozJ3geRuAWE_ht8oHykcVe1kMh5BNkKT8jNyDUHLn4y922t3Z80-FEuvzbPMV5rAOgwhDhVlxETUQTaH4l956kO8WY_NTh6sppLo0XwsXFgRc-3ajy3Q5yYRMmJsP-USMXt6-4-4q1Uz5E8iQfsmoovPkJr4zTHyHGPavmqr2F8fGZLtCxlTvd6X3KV81BIRLvDyX4KEsD1ZlAx7R3Ri_xz6umSqEpkEVj-HFyFR7oTV8LtoDps9RdjY6cYJTOIZRo_s4oaBNjBmdW5zP0beUk_E-TzCsKOsRUCTuSBDbEI33-j_qk-AM7EtEthGFKYGvE8ekrnggiPUSTVwvV33p9OB6a5jOJdmjC0ykdYgYeGYnlXT7S3gbNU4annsDQTeobr4s2uGe8KQLm-9mfvAhPm-2zslUnbPtuz31xIoNv7vfnKdtAPyPTYXZBH_YiE0eGOqy0WP0vIzDm33E2iEplnGxos53gM7xtjIq3jX9NrwWT7Mr9L9gYTZOrJIBvEyQnmt0jrItagbEMLoQixh9-vS7SAy5TnuOEb9DyFVnYecI62eSAgrwa78U1G6LYcsPN-Xsqe2NAXgts2RVZe7vJSo8e2usg-HkxhlHDKggQjWRaKKVwZV6NyW6QfdYzutv_BkDUKWNxCivaU9BccBXW4sSjLqD8PQMNOXeNL7vTZXLyds4isXREh5cui12GG-MLU7aBrYNQTzYytXOeH_ESc8ib0bIN3PpqRvhErVMR9EFbgNWHxLn2qA6aT0rR4nZL_2fa7Cp9PBqM7-Zppt0O6k6WB1byRorYxBSIrZ5QohfutdwnnLUNjBxgNspTdmjzalXcJP3sqmMciFLzSXA6q9p6cb8SBOOAlJErIuYOCzozAGFO10B089Ps0WSMqhxbTBNQatkfDRJvdMoXV3Wch2yACJXFtC0lk_qswFMjidqhPKUQPPhUrBOKuO_m5QesXwP64CajmvNhP_zBlUAtojaDC3LrmgwN7klZDrx70WOcrTLntTrapzgPFrnEc2RAORNISfNXWBHiyxoaxwiDSilE9NGLPkxTpVp9efVZm5NqK6t1x6F0SkCfa6Rix/download)   
              <img src="https://github.com/yunjunz/PySAR/blob/master/docs/resources/vel_KujuAlosAT422F650.png" width="800">  

      cd KujuAlosAT422F650/PYSAR
      pysarApp.py KujuAlosAT422F650.template
      view.py velocity_masked.h5 -d demRadar.h5 -u cm -m -2.5 -M 0.5 -c jet_r --lalo-label

  By default, it's using ROI_PAC product in radar coordinate in ROIPAC/RADAR folder; if you want to try PySAR with geo coordinate ROI_PAC product in ROIPAC/GEO folder, edit "Data Loading" part in template file: comment out the "RADAR COORD ROIPAC PRODUCTS" part and un-comment "GEO COORD ROIPAC PRODUCTS" part, and re-run pysarApp.py
   
### Reference
Yunjun, Z., Amelung F., Aoki Y., (2016). Poster: A time series InSAR survey of volcanic deformation in Kyushu, SW Japan with JERS and ALOS data (G51B-1113). AGU Fall Meeting 2016, Dec 12-16, 2016, San Francisco, CA, USA.