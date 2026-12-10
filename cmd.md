# Commands

## 1. Train model on the VOC

```bash
./darknet detector train cfg/voc.data cfg/yolov3-voc.cfg darknet53.conv.74
```

## 2. Test model trained on the VOC

```bash
./darknet detector test cfg/voc.data cfg/myyolov3-voc.cfg backup/myyolov3-voc.backup data/dog.jpg
```

## 3. Train model on the COCO

```bash
./darknet detector train cfg/coco.data cfg/yolov3.cfg darknet53.conv.74

nohup ./darknet detector train cfg/coco.data cfg/yolov3.cfg darknet53.conv.74 > train-coco.log 2>&1 &
```

**Conduct this command with AlexeyAB darkent**
```bash
./darknet detector train ../network-slimming/darknet/cfg/coco.data ../network-slimming/darknet/cfg/yolov3.cfg ../network-slimming/darknet/backup/yolov3.backup -map
```

## 4. Set Up Image Lists (COCO)

```bash
paste <(awk "{print \"$PWD\"}" <5k.part) 5k.part | tr -d '\t' > 5k.txt
paste <(awk "{print \"$PWD\"}" <trainvalno5k.part) trainvalno5k.part | tr -d '\t' > trainvalno5k.txt
```


## 5. Test model trained on the COCO

```bash
./darknet detector test cfg/coco.data cfg/yolov3.cfg backup/yolov3.backup data/dog.jpg
```

## 6. Validate trained model on the COCO

**Wrong Command**
```bash
./darknet detector valid cfg/coco.data cfg/yolov3.cfg backup/yolov3_170000.weights -iou_thresh 0.5 -thresh 0.5
```

**Wrong Command**
```bash
python test.py --model ../../darknet/cfg/yolov3.cfg --weights ../../darknet/backup/yolov3_195000.weights --data ../../darknet/cfg/coco.data --batch_size 64 --iou_thres 0.5
```

**Conduct this command with AlexeyAB darkent**
```bash
./darknet detector map ../network-slimming/darknet/cfg/coco.data ../network-slimming/darknet/cfg/yolov3.cfg ../network-slimming/darknet/backup/yolov3_262500.weights -points 101
```

## 7. Setup darknet-AlexeyAB

```bash
git submodule update --init --recursive
mkdir build_release && cd build_release
cmake ..   -DENABLE_CUDA=ON   -DENABLE_CUDNN=ON   -DENABLE_OPENCV=ON   -DENABLE_CUDNN_HALF=ON   -DCUDA_ARCHITECTURES=native
cmake --build . --target install --parallel 8
```

## 8. Train YOLOv3 with darknet-AlexeyAB

```bash
cd darknet-AlexeyAB
./darknet detector train ../darknet/cfg/coco-person.data ../darknet/cfg/yolov3-person.cfg ../darknet/darknet53.conv.74 -map
```
