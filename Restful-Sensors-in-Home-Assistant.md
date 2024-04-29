## Here are some examples of sensors:

```
rest:          
  - resource: "https:// {Home Pro IP}/electricity"
    scan_interval: 15
    method: GET
    verify_ssl: false #ignore self signed cert error
    headers:
      Content-Type: application/json
    sensor:
        - name: HomeProElecDmnd
          unique_id: V9QZnXbiGLgofi2BDyyGxxiZv6D5vNFtrsdKpT
          device_class: power
          state_class: total
          json_attributes_path: "$.consum"
          value_template: "{{ value_json.consum.instdmand | float(0) /10000 }}"
          unit_of_measurement: "kW"
          json_attributes:
                - "type"
                - "lastupdated"
                - "unit"
        - name: HomeProElecConsum
          unique_id: Q04mNWujAa6q7JLujB0vSofiuxaZN5r82hOZoX
          device_class: energy
          state_class: total_increasing
          json_attributes_path: "$.consum"
          value_template: "{{ value_json.consum.consumption | float(0) /10000 }}"
          unit_of_measurement: "kWh"
          json_attributes:
                - "type"
                - "lastupdated"
                - "unit"
                
  - resource: "https://{Home Pro IP}/gas"
    scan_interval: 1800
    method: GET
    verify_ssl: false #ignore self signed cert error
    headers:
      Content-Type: application/json
    sensor:
        - name: HomeProGasConsum
          unique_id: I4vXV48RvgpnLQicu6wy21YU6Stu4Y2K
          device_class: gas
          state_class: total_increasing
          json_attributes_path: "$.consum"
          value_template: "{{ value_json.consum.consumption | float(0) /1000 }}"
          unit_of_measurement: "m³"
          json_attributes:
                - "type"
                - "lastupdated"
                - "unit"
```