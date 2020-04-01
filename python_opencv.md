```python
import cv2

index=0
cap = cv2.VideoCapture(1)
#cap.set(cv2.cv.CV_CAP_PROP_FRAME_WIDTH, 480)
#cap.set(cv2.cv.CV_CAP_PROP_FRAME_HEIGHT, 320)
while(1):
    # get a frame
    ret, frame = cap.read()
    # show a frame
    
    f1 = cv2.resize(frame,(480,320))
    f2 = cv2.imencode('.jpg',f1)
    cv2.imshow("capture", f1)
    print f2

    key = cv2.waitKey(33) & 0xFF
    if key== ord('q'):
        break
    if key == ord('p'):
        index+=1
        cv2.imwrite("img%05d.jpg"%index, frame)
        print 'save img%05d.jpg'%index
cap.release()
cv2.destroyAllWindows()
```

