import cv2
import numpy as np
from Message import send_sms
import time
from threading import Thread

# Modification

Detection_Class = ["cell phone"]
Waiting_time = 60


#Default Settings
sec = 60
timer_control = True


def timer():
    global sec,timer_control
    print(timer_control)
    while True:
        if not timer_control:
            break
        time.sleep(1)
        # print(sec)
        sec += 1

timer_Thread = Thread(target=timer)

def detection():
    # Load YOLO
    
    global timer_control,timer_Thread,sec,Waiting_time,Detection_Class
    net = cv2.dnn.readNet("yolov3.weights", "yolov3.cfg")
    layer_names = net.getLayerNames()
    output_layers = [layer_names[i - 1] for i in net.getUnconnectedOutLayers()]

    with open("coco.names", "r") as f:
        classes = [line.strip() for line in f.readlines()]

    # Start webcam feed
    cap = cv2.VideoCapture(0,cv2.CAP_DSHOW)  # 0 for default camera

    print('running')
    while True:
        ret, frame = cap.read()  # Capture frame-by-frame
        if not ret:
            print("Failed to grab frame")
            break

        height, width, channels = frame.shape

        # Prepare the frame for YOLO
        blob = cv2.dnn.blobFromImage(frame, 0.00392, (416, 416), (0, 0, 0), True, crop=False)
        net.setInput(blob)
        outs = net.forward(output_layers)

        # Processing each detected object
        class_ids = []
        confidences = []
        boxes = []

        for out in outs:
            for detection in out:
                scores = detection[5:]
                class_id = np.argmax(scores)
                confidence = scores[class_id]
                if confidence > 0.5:  # Confidence threshold
                    # Object detected
                    center_x = int(detection[0] * width)
                    center_y = int(detection[1] * height)
                    w = int(detection[2] * width)
                    h = int(detection[3] * height)

                    # Rectangle coordinates
                    x = int(center_x - w / 2)
                    y = int(center_y - h / 2)

                    boxes.append([x, y, w, h])
                    confidences.append(float(confidence))
                    class_ids.append(class_id)

        # Non-max suppression to remove redundant overlapping boxes with lower confidence
        indexes = cv2.dnn.NMSBoxes(boxes, confidences, 0.5, 0.4)

        # Display detected objects on the frame
        font = cv2.FONT_HERSHEY_PLAIN
        colors = np.random.uniform(0, 255, size=(len(classes), 3))

        for i in range(len(boxes)):
            if i in indexes and classes[class_ids[i]] in Detection_Class:
                if sec > Waiting_time:
                    sec = 0
                    print("Sending SMS")
                    response = send_sms(str(classes[class_ids[i]]) + " Detected.")
                x, y, w, h = boxes[i]
                label = str(classes[class_ids[i]])
                color = colors[class_ids[i]]
                cv2.rectangle(frame, (x, y), (x + w, y + h), color, 2)
                cv2.putText(frame, label, (x, y - 10), font, 1, color, 2)

        # Show the resulting frame with object detection
        cv2.imshow("Webcam Object Detection", frame)

        # Break loop on 'q' key press
        if cv2.waitKey(1) & 0xFF == ord('q'):
            timer_control = True
            timer_Thread.join()
            break

if __name__ == "__main__":
    timer_Thread.start()
    detection()
