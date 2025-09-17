# preparation-for-quant
Microsoft Windows [版本 10.0.26100.6584]
(c) Microsoft Corporation。保留所有权利。

(base) C:\Users\73915>conda install xgboost
Channels:
 - defaults
Platform: win-64
Collecting package metadata (repodata.json): done
Solving environment: done

## Package Plan ##

  environment location: D:\anaconda

  added / updated specs:
    - xgboost


The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    _py-xgboost-mutex-2.0      |            cpu_2          16 KB
    ca-certificates-2025.9.9   |       haa95532_0         127 KB
    certifi-2025.8.3           |  py312haa95532_0         160 KB
    libxgboost-3.0.1           |       h585ebfc_0         2.7 MB
    openssl-3.0.17             |       h35632f6_0         7.8 MB
    py-xgboost-3.0.1           |  py312haa95532_0         411 KB
    ucrt-10.0.22621.0          |       haa95532_0         620 KB
    vc-14.42                   |       haa95532_5          11 KB
    vc14_runtime-14.44.35208   |      h4927774_10         825 KB
    vs2015_runtime-14.44.35208 |      ha6b5a95_10          19 KB
    xgboost-3.0.1              |  py312haa95532_0          14 KB
    ------------------------------------------------------------
                                           Total:        12.7 MB

The following NEW packages will be INSTALLED:

  _py-xgboost-mutex  pkgs/main/win-64::_py-xgboost-mutex-2.0-cpu_2
  libxgboost         pkgs/main/win-64::libxgboost-3.0.1-h585ebfc_0
  py-xgboost         pkgs/main/win-64::py-xgboost-3.0.1-py312haa95532_0
  ucrt               pkgs/main/win-64::ucrt-10.0.22621.0-haa95532_0
  vc14_runtime       pkgs/main/win-64::vc14_runtime-14.44.35208-h4927774_10
  xgboost            pkgs/main/win-64::xgboost-3.0.1-py312haa95532_0

The following packages will be UPDATED:

  ca-certificates                      2025.2.25-haa95532_0 --> 2025.9.9-haa95532_0
  certifi                         2025.4.26-py312haa95532_0 --> 2025.8.3-py312haa95532_0
  openssl                                 3.0.16-h3f729d1_0 --> 3.0.17-h35632f6_0
  vc                                       14.40-h2eaa2aa_1 --> 14.42-haa95532_5
  vs2015_runtime                     14.40.33807-h98bb1dd_1 --> 14.44.35208-ha6b5a95_10


Proceed ([y]/n)? y


Downloading and Extracting Packages:

Preparing transaction: done
Verifying transaction: done
Executing transaction: done

(base) C:\Users\73915>conda install scikit-learn
Channels:
 - defaults
Platform: win-64
Collecting package metadata (repodata.json): done
Solving environment: done

## Package Plan ##

  environment location: D:\anaconda

  added / updated specs:
    - scikit-learn


The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    scikit-learn-1.7.1         |  py312h3fbe716_0         9.7 MB
    ------------------------------------------------------------
                                           Total:         9.7 MB

The following packages will be UPDATED:

  scikit-learn                        1.5.1-py312h0158946_0 --> 1.7.1-py312h3fbe716_0


Proceed ([y]/n)? y


Downloading and Extracting Packages:

Preparing transaction: done
Verifying transaction: done
Executing transaction: done

(base) C:\Users\73915>conda install tensorflow
Channels:
 - defaults
Platform: win-64
Collecting package metadata (repodata.json): done
Solving environment: done

## Package Plan ##

  environment location: D:\anaconda

  added / updated specs:
    - tensorflow


The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    absl-py-2.1.0              |  py312haa95532_0         240 KB
    arrow-cpp-19.0.0           |       h800e9c8_5         7.7 MB
    astunparse-1.6.3           |             py_0          17 KB
    aws-c-auth-0.9.0           |       h02ab6af_2         123 KB
    aws-c-cal-0.9.2            |       h02ab6af_1          57 KB
    aws-c-common-0.12.4        |       h02ab6af_0         263 KB
    aws-c-compression-0.3.1    |       h02ab6af_2          32 KB
    aws-c-event-stream-0.5.6   |       h02ab6af_0          65 KB
    aws-c-http-0.10.4          |       h02ab6af_0         216 KB
    aws-c-io-0.21.4            |       h02ab6af_0         188 KB
    aws-c-mqtt-0.13.3          |       h02ab6af_0         215 KB
    aws-c-s3-0.8.7             |       h02ab6af_0         136 KB
    aws-c-sdkutils-0.2.4       |       h02ab6af_1          64 KB
    aws-checksums-0.2.7        |       h02ab6af_1         101 KB
    aws-crt-cpp-0.34.0         |       h885b0b7_0         360 KB
    aws-sdk-cpp-1.11.638       |       hf0af688_0         3.2 MB
    curl-8.15.0                |       hf943856_0         192 KB
    gast-0.6.0                 |     pyhd3eb1b0_0          25 KB
    giflib-5.2.2               |       h7edc060_0         105 KB
    google-pasta-0.2.0         |     pyhd3eb1b0_0          46 KB
    grpcio-1.71.0              |  py312hbb1fe6b_0         1.0 MB
    keras-3.11.2               |  py312h51baaa3_0         3.5 MB
    libabseil-20250127.0       | cxx17_h52369b4_0         1.9 MB
    libcurl-8.15.0             |       h2300eb9_0         401 KB
    libgrpc-1.71.0             |       hf4237ab_0        15.2 MB
    libprotobuf-5.29.3         |       h65a231f_1         7.5 MB
    libre2-11-2024.07.02       |       h5da7b33_0         300 KB
    libssh2-1.11.1             |       h2addb87_0         312 KB
    ml_dtypes-0.5.1            |  py312h094160a_0         192 KB
    namex-0.1.0                |  py312haa95532_0          19 KB
    opt_einsum-3.3.0           |     pyhd3eb1b0_1          57 KB
    optree-0.14.1              |  py312h214f63a_0         356 KB
    orc-2.1.1                  |       hd1c1d5c_0         1.3 MB
    protobuf-5.29.3            |  py312h5da7b33_0         509 KB
    pyarrow-19.0.0             |  py312h885b0b7_2         5.3 MB
    python-flatbuffers-24.3.25 |  py312haa95532_0          74 KB
    re2-2024.07.02             |       h214f63a_0         244 KB
    tensorboard-2.18.0         |  py312haa95532_0         5.5 MB
    tensorboard-data-server-0.7.0|  py312haa95532_1          17 KB
    tensorflow-2.18.1          |cpu_py312h6605a60_0          38 KB
    tensorflow-base-2.18.1     |cpu_py312h1ab519a_0       212.8 MB
    termcolor-2.1.0            |  py312haa95532_0          12 KB
    ------------------------------------------------------------
                                           Total:       269.9 MB

The following NEW packages will be INSTALLED:

  absl-py            pkgs/main/win-64::absl-py-2.1.0-py312haa95532_0
  astunparse         pkgs/main/noarch::astunparse-1.6.3-py_0
  gast               pkgs/main/noarch::gast-0.6.0-pyhd3eb1b0_0
  google-pasta       pkgs/main/noarch::google-pasta-0.2.0-pyhd3eb1b0_0
  grpcio             pkgs/main/win-64::grpcio-1.71.0-py312hbb1fe6b_0
  keras              pkgs/main/win-64::keras-3.11.2-py312h51baaa3_0
  libre2-11          pkgs/main/win-64::libre2-11-2024.07.02-h5da7b33_0
  ml_dtypes          pkgs/main/win-64::ml_dtypes-0.5.1-py312h094160a_0
  namex              pkgs/main/win-64::namex-0.1.0-py312haa95532_0
  opt_einsum         pkgs/main/noarch::opt_einsum-3.3.0-pyhd3eb1b0_1
  optree             pkgs/main/win-64::optree-0.14.1-py312h214f63a_0
  python-flatbuffers pkgs/main/win-64::python-flatbuffers-24.3.25-py312haa95532_0
  tensorboard        pkgs/main/win-64::tensorboard-2.18.0-py312haa95532_0
  tensorboard-data-~ pkgs/main/win-64::tensorboard-data-server-0.7.0-py312haa95532_1
  tensorflow         pkgs/main/win-64::tensorflow-2.18.1-cpu_py312h6605a60_0
  tensorflow-base    pkgs/main/win-64::tensorflow-base-2.18.1-cpu_py312h1ab519a_0
  termcolor          pkgs/main/win-64::termcolor-2.1.0-py312haa95532_0

The following packages will be UPDATED:

  arrow-cpp                               16.1.0-h7cd61ee_0 --> 19.0.0-h800e9c8_5
  aws-c-auth                              0.6.19-h2bbff1b_0 --> 0.9.0-h02ab6af_2
  aws-c-cal                               0.5.20-h2bbff1b_0 --> 0.9.2-h02ab6af_1
  aws-c-common                             0.8.5-h2bbff1b_0 --> 0.12.4-h02ab6af_0
  aws-c-compression                       0.2.16-h2bbff1b_0 --> 0.3.1-h02ab6af_2
  aws-c-event-stream                      0.2.15-hd77b12b_0 --> 0.5.6-h02ab6af_0
  aws-c-http                              0.6.25-h2bbff1b_0 --> 0.10.4-h02ab6af_0
  aws-c-io                               0.13.10-h2bbff1b_0 --> 0.21.4-h02ab6af_0
  aws-c-mqtt                              0.7.13-h2bbff1b_0 --> 0.13.3-h02ab6af_0
  aws-c-s3                                0.1.51-h2bbff1b_0 --> 0.8.7-h02ab6af_0
  aws-c-sdkutils                           0.1.6-h2bbff1b_0 --> 0.2.4-h02ab6af_1
  aws-checksums                           0.1.13-h2bbff1b_0 --> 0.2.7-h02ab6af_1
  aws-crt-cpp                            0.18.16-hd77b12b_0 --> 0.34.0-h885b0b7_0
  aws-sdk-cpp                            1.10.55-hd77b12b_0 --> 1.11.638-hf0af688_0
  curl                                     8.9.1-h3f729d1_0 --> 8.15.0-hf943856_0
  giflib                                   5.2.1-h8cc25b3_3 --> 5.2.2-h7edc060_0
  libabseil                     20240116.2-cxx17_h5da7b33_0 --> 20250127.0-cxx17_h52369b4_0
  libcurl                                  8.9.1-h0416ee5_0 --> 8.15.0-h2300eb9_0
  libgrpc                                 1.62.2-hf25190f_0 --> 1.71.0-hf4237ab_0
  libprotobuf                             4.25.3-hf2fb9eb_0 --> 5.29.3-h65a231f_1
  libssh2                                 1.11.0-h291bd65_0 --> 1.11.1-h2addb87_0
  orc                                      2.0.1-hd8d391b_0 --> 2.1.1-hd1c1d5c_0
  protobuf                           4.25.3-py312h958608f_0 --> 5.29.3-py312h5da7b33_0
  pyarrow                            16.1.0-py312h0158946_0 --> 19.0.0-py312h885b0b7_2
  re2                                 2022.04.01-hd77b12b_0 --> 2024.07.02-h214f63a_0


Proceed ([y]/n)? y


done

(base) C:\Users\73915>

