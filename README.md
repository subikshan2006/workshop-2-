
# workshop03--Canny Edge Detection

## Name: subikshan p
## Reg.no: 212223240161
### Code
```
import cv2
import matplotlib.pyplot as plt
img = cv2.imread('subikshan.jpg',cv2.IMREAD_GRAYSCALE)
blurred =cv2.GaussianBlur(img, (5,5),0)
edges = cv2.Canny(blurred, 50, 150)
plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()

```
## Output
<img width="752" height="241" alt="image" src="https://github.com/user-attachments/assets/c1eef734-1953-40dc-8d3a-e3a7c21e845a" />

