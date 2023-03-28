# Racecapture Communication Process

Subject to change once we realize that things don't work.

### Hardware interlude
The racecapture uses RS232 like a well designed peripheral, while the edison exposes its internal ttl serial arduino-style. Some conversion is required to avoid getting gibberish. The software-in-the-loop (SITL) will not account for that conversion in any way.

### Message Schema
![Racecapture Serial Protocol -1](https://user-images.githubusercontent.com/22623003/228387354-0f5fed0c-9ac4-453d-a619-7f18975ea36f.jpg)

### Encoding (racecapture side)
![Racecapture Serial Protocol -2](https://user-images.githubusercontent.com/22623003/228387503-419c9557-393f-45d7-8d1e-a8153bce718a.jpg)

### Decoding (edison side)
![Racecapture Serial Protocol -3](https://user-images.githubusercontent.com/22623003/228387543-728a56e5-c3f6-410c-8cd5-c40b096c4a62.jpg)
