# Jsteg

### Jsteg is a package for hiding data inside JPEG files with a technique known as steganography. This is accomplished by copying each bit of the data into the least-significant bits (LSB) of the image. The amount of data that can be hidden depends on the file size of the jpeg; it takes about 10-14 bytes of jpeg to store each byte of the hidden data.


## Installation of jsteg

sudo wget -O /usr/bin/jsteg https://github.com/lukechampine/jsteg/releases/download/v0.1.0/jsteg-linux-amd64

![image](https://github.com/Deekshith19/Stegnography/assets/56424454/5d9be9a7-817a-410b-a7bb-35f96075bffa)

sudo chmod +x /usr/bin/jsteg

![image](https://github.com/Deekshith19/Stegnography/assets/56424454/04fa9064-8f9e-45d1-a829-f76a3d9bb023)


sudo wget -O /usr/bin/slink https://github.com/lukechampine/jsteg/releases/download/v0.2.0/slink-linux-amd64

![image](https://github.com/Deekshith19/Stegnography/assets/56424454/dec7199c-efb9-4de4-9f53-06c6af61b541)


 chmod +x /usr/bin/slink

![image](https://github.com/Deekshith19/Stegnography/assets/56424454/5525b6bb-3421-487e-b7fa-fcebd4bbbb51)


## Embedding a file in an image:

jsteg hide <in.jpg> <secret file name> <out.jpg>

![image](https://github.com/Deekshith19/Stegnography/assets/56424454/938d27df-17a2-4a53-8f94-3db058bbf13a)


## Dislodging a file from the image:

jsteg reveal <in.jpg> <output file name>

![image](https://github.com/Deekshith19/Stegnography/assets/56424454/e142c27b-7084-4a15-9d83-f935782283bf)
