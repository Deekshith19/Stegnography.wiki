## Python Code for PSNR

from PIL import Image
import numpy as np


cover_image_path = "path_to_cover_image.jpg"
stego_image_path = "path_to_stego_image.jpg"


cover_img = Image.open(cover_image_path)
stego_img = Image.open(stego_image_path)

cover_img = cover_img.resize(stego_img.size)

cover_npy = np.array(cover_img)
stego_npy = np.array(stego_img)

mse = np.mean((cover_npy - stego_npy) ** 2)
MAX_PKL_VAL = 255.0


psnr = 10 * np.log10((MAX_PKL_VAL ** 2) / mse)

print(f"Peak Signal to Noise Ratio: {psnr}")

![image](https://github.com/Deekshith19/Stegnography/assets/56424454/76805a29-bb89-454f-af02-a42f8a45e7d8)

![image](https://github.com/Deekshith19/Stegnography/assets/56424454/fc089442-1906-4fff-9c35-52894a8e30de)
