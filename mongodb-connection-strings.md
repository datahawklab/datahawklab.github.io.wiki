Standard Format
DNS seed list format

**Standard format**
* standalone clusters
* replica sets
* sharded clusters

**DNS Seed list format**
* provides a DNS server list to our connection string
* ability to change servers in rotation without reconfiguring clients   

## Mongodb shell:
![image](https://github.com/datahawklab/datahawklab.github.io/assets/91769455/aee8f40f-01ba-44bc-b946-8c1efb085345)


`MY_ATLAS_CONNECTION_STRING=$(atlas clusters connectionStrings describe myAtlasClusterEDU | sed "1 d")   `

`mongosh -u myAtlasDBUser -p myatlas-001 $MY_ATLAS_CONNECTION_STRING`
![image](https://github.com/datahawklab/datahawklab.github.io/assets/91769455/943c3ebc-0e5f-4d1e-9c55-813c5f0523d1)
