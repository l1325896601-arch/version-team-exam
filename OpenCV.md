

# **opencv**

## *Task 01*

```c++
// 导入opencv库
#include <opencv2/opencv.hpp>
#include <iostream>

using namespace cv;
using namespace std;

int main() {
    // 读取图片
    Mat img = imread("dish.png");
    if (img.empty()) {
        cout << "咋回事啊 小老弟 哥们没找着啊" << endl;
        return -1;
    }
    
    // 将彩色图转换为灰度图 COLOR_BGR2GRAY是OpenCV的颜色空间转换常量
    //Mat（矩阵 Marix） 是c++中OpenCV的核心库 用于存储灰度图 彩色图
    Mat gray_img;
    cvtColor(img, gray_img, COLOR_BGR2GRAY);
    
    // 显示灰度图（创建名为"Gray Image"的窗口展示）
    imshow("Gray Image", gray_img);
    // 保存灰度图到当前目录
    imwrite("gray_result.png", gray_img);
    
    // 按下任意按键后关闭所有窗口
    waitKey(0);
    destroyAllWindows();
    return 0;
}

```



```python
# 导入opencv库
import cv2

# 读取图片
img = cv2.imread("dish.png")
if img is None:
    print("咋回事啊 小老弟 哥们没找着啊")
else:
    # 将彩色图转换为灰度图 cv2.COLOR_BGR2GRAY是OpenCV的颜色空间转换常量
    gray_img = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    
    # 显示灰度图（创建名为"Gray Image"的窗口展示）
    cv2.imshow("Gray Image", gray_img)
    # 保存灰度图到当前目录
    cv2.imwrite("gray_result.png", gray_img)
    
    # 按下任意按键后关闭所有窗口（0表示无限等待） 
    cv2.waitKey(0)
    cv2.destroyAllWindows()

```

![](/home/leo/图片/截图/task_01.png)



## *Task 02*

```c++
#include <opencv2/opencv.hpp>
#include <iostream>

using namespace cv;
using namespace std;

int main() {
    // 读取图片
    //Mat（矩阵 Marix） 是c++中OpenCV的核心库 用于存储灰度图 彩色图
    Mat img = imread("dish.png");
    if (img.empty()) {
        cout << "给我当日本人整呢？" << endl;
        return -1;
    }
    
    // OpenCV中像素值为[255,255,255]表示纯白色
    // 下限和上限都设为255，精准匹配纯白色背景
    Scalar lower_white(255, 255, 255);
    Scalar upper_white(255, 255, 255);
    
    // 创建掩码：找到图片中白色的区域
    Mat mask;
    inRange(img, lower_white, upper_white, mask);
    
    // 将掩码中白色替换为黑色
    img.setTo(Scalar(0, 0, 0), mask);
    
    // 显示处理后的图片
    imshow("White to Black Background", img);
    // 保存结果
    imwrite("black_bg_result.png", img);
    
    waitKey(0);
    destroyAllWindows();
    return 0;
}

```



```python
# 导入numpy 处理数组 在python中图片属于数组
import cv2
import numpy as np

# 读取图片
img = cv2.imread("dish.png")
if img is None:
    print("给我当日本人整呢？")
else:
    # OpenCV中像素值为[255,255,255]表示纯白色
    # 下限和上限都设为255，精准匹配纯白色背景
    lower_white = np.array([255, 255, 255])
    upper_white = np.array([255, 255, 255])
    
    # 创建掩码：找到图片中白色的区域
    mask = cv2.inRange(img, lower_white, upper_white)
    
    # 将掩码中白色替换为黑色
    img[mask == 255] = [0, 0, 0]
    
    # 显示处理后的图片
    cv2.imshow("White to Black Background", img)
    # 保存结果
    cv2.imwrite("black_bg_result.png", img)
    
    cv2.waitKey(0)
    cv2.destroyAllWindows()

```





![](/home/leo/图片/截图/task_02.png)







## *Task 03*

```c++
// 写c++才是真的误闯天家 49年入国军？？？？(c++用了点ai 有些真没学到 eg <aldorithm>)
#include <opencv2/opencv.hpp>
#include <iostream>


using namespace cv;
using namespace std;

int main() {
    // 读取图片
    //Mat（矩阵 Marix） 是c++中OpenCV的核心库 用于存储灰度图 彩色图
    Mat img = imread("dish.png");
    if (img.empty()) {
        cout << "你敢耍我是吧！！！！！！！！！" << endl;
        return -1;
    }
    
    // 分离BGR通道 嗨害嗨 又记了一个单词 split 分离
    vector<Mat> channels;
    split(img, channels);
    Mat b_channel = channels[0];
    Mat g_channel = channels[1];
    Mat r_channel = channels[2];
    
    // 创建纯黑背景图来单独显示通道
    // 0 填充即为黑色
    Mat black = Mat::zeros(b_channel.size(), b_channel.type());
    
    // 单独显示各通道：将其他通道设为黑色，只保留目标通道
    Mat r_img, g_img, b_img;
    vector<Mat> r_vec = {black, black, r_channel};
    merge(r_vec, r_img);
    vector<Mat> g_vec = {black, g_channel, black};
    merge(g_vec, g_img);
    vector<Mat> b_vec = {b_channel, black, black};
    merge(b_vec, b_img);
    
    // 显示各通道图片
    imshow("R Channel", r_img);
    imshow("G Channel", g_img);
    imshow("B Channel", b_img);
    
    // 保存各通道结果
    imwrite("r_channel.png", r_img);
    imwrite("g_channel.png", g_img);
    imwrite("b_channel.png", b_img);
    
    waitKey(0);
    destroyAllWindows();
    return 0;
}

```



```python
#误闯天家 opencv里是BGR 给哥们当日本人整呢
import cv2
import numpy as np

# 读取图片
img = cv2.imread("dish.png")
if img is None:
    print("你敢耍我是吧")
else:
    # 分离BGR通道 嗨害嗨 又记了一个单词 split 分离
    b_channel, g_channel, r_channel = cv2.split(img)
    
    # 创建纯黑背景图来单独显示通道
    #0 填充即为黑色
    black = np.zeros_like(b_channel)
    
    # 单独显示R通道：将G、B通道设为黑色，只保留R通道
    r_img = cv2.merge([black, black, r_channel])
    # 单独显示G通道：将B、R通道设为黑色，只保留G通道
    g_img = cv2.merge([black, g_channel, black])
    # 单独显示B通道：将G、R通道设为黑色，只保留B通道
    b_img = cv2.merge([b_channel, black, black])
    
    # 显示各通道图片
    cv2.imshow("R Channel", r_img)
    cv2.imshow("G Channel", g_img)
    cv2.imshow("B Channel", b_img)
    
    # 保存各通道结果
    cv2.imwrite("r_channel.png", r_img)
    cv2.imwrite("g_channel.png", g_img)
    cv2.imwrite("b_channel.png", b_img)
    
    cv2.waitKey(0)
    cv2.destroyAllWindows()

```

![](/home/leo/图片/截图/task_03.png)

## Task 04

```c++
// 如果这题的python有些云里雾里 c++这合理吗？？？？？？
#include <opencv2/opencv.hpp>
#include <iostream>
#include <vector>

using namespace cv;
using namespace std;

int main() {
    // 读取图片
    Mat img = imread("dish.png");
    if (img.empty()) {
        cout << "闹麻了 去看看眼睛吧 路径都能搞错" << endl;
        return -1;
    }
    
    // 转为灰度图
    Mat gray;
    cvtColor(img, gray, COLOR_BGR2GRAY);
    
    // 二值化处理（将灰度图转为黑白二值图，127为阈值，255为最大值）
    // THRESH_BINARY_INV表示反二值化，文字变为白色，背景为黑色
    Mat binary;
    threshold(gray, binary, 127, 255, THRESH_BINARY_INV);
    
    // 膨胀处理（让文字区域更连贯，便于描边，定义3x3的膨胀核）
    Mat kernel = getStructuringElement(MORPH_RECT, Size(3, 3));
    //dilate c++中的膨胀
    Mat dilate;
    dilate(binary, dilate, kernel, Point(-1, -1), 1);
    
    // 查找轮廓（只找最外层轮廓，忽略层级） 这也不是四级单词啊 闹麻了
    vector<vector<Point>> contours;
    vector<Vec4i> hierarchy;
    findContours(dilate, contours, hierarchy, RETR_EXTERNAL, CHAIN_APPROX_SIMPLE);
    
    // 用红线圈出轮廓（2为线条宽度）
    drawContours(img, contours, -1, Scalar(0, 0, 255), 2);
    
    imshow("Red Line on Text", img);
    imwrite("red_line_text.png", img);
    
    waitKey(0);
    destroyAllWindows();
    return 0;
}

```



```python
#这题真有些云里雾里 
import cv2
import numpy as np

# 读取图片
img = cv2.imread("dish.png")
if img is None:
    print("闹麻了 去看看眼睛吧 路径都能搞错")
else:
    # 转为灰度图
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    
    # 二值化处理（将灰度图转为黑白二值图，127为阈值，255为最大值）
    # cv2.THRESH_BINARY_INV表示反二值化，文字变为白色，背景为黑色
    ret, binary = cv2.threshold(gray, 127, 255, cv2.THRESH_BINARY_INV)
    
    # 膨胀处理（让文字区域更连贯，便于描边，定义3x3的膨胀核） 
    kernel = np.ones((3, 3), np.uint8)
    dilate = cv2.dilate(binary, kernel, iterations=1)
    
    # 查找轮廓（只找最外层轮廓，忽略层级）  这也不是四级单词啊 闹麻了
    contours, hierarchy = cv2.findContours(dilate, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    
    # 用红线圈出轮廓（2为线条宽度）
    cv2.drawContours(img, contours, -1, (0, 0, 255), 2)
    
    cv2.imshow("Red Line on Text", img)
    cv2.imwrite("red_line_text.png", img)
    
    cv2.waitKey(0)
    cv2.destroyAllWindows()

```



![](/home/leo/图片/截图/task_04.png)

## *Task 05*

```c++
// c++这个 我基本是ai的 真有点搞不懂 我再努力一下！！！！！！！！！
#include <opencv2/opencv.hpp>
#include <iostream>
#include <cmath>

using namespace cv;
using namespace std;

int main() {
    // 读取图片
    Mat img = imread("dish.png");
    if (img.empty()) {
        cout << "都到最后一个了 还敢耍我 呔 吃我一雷" << endl;
        return -1;
    }
    
    // 获取图片的高度和宽度
    int h = img.rows;
    int w = img.cols;
    // 计算旋转中心（图片中心）
    Point2f center(w / 2.0f, h / 2.0f);
    
    // 生成旋转矩阵：旋转中心、旋转角度（-45表示向左旋转45°）、缩放比例
    Mat M = getRotationMatrix2D(center, -45, 1.0);
    
    // 计算旋转后的图片尺寸，避免内容被裁剪
    int new_w = int(h * abs(M.at<double>(0, 1)) + w * abs(M.at<double>(0, 0)));
    int new_h = int(h * abs(M.at<double>(0, 0)) + w * abs(M.at<double>(0, 1)));
    
    // 调整旋转矩阵的偏移量，让旋转后的图片居中
    M.at<double>(0, 2) += (new_w - w) / 2.0;
    M.at<double>(1, 2) += (new_h - h) / 2.0;
    
    // 执行旋转操作
    Mat rotated_img;
    warpAffine(img, rotated_img, M, Size(new_w, new_h));
    
    // 显示和保存结果
    imwrite("turn left_45_left.png", rotated_img);
    
    waitKey(0);
    destroyAllWindows();
    return 0;
}

```



```python
# 这个更是迷迷糊糊的没边了 在网上跟教程走一遍 又找ai教了一遍
import cv2
import numpy as np

# 读取图片
img = cv2.imread("dish.png")
if img is None:
    print("都到最后一个了 还敢耍我 呔 吃我一雷")
else:
    # 获取图片的高度和宽度
    h, w = img.shape[:2]
    # 计算旋转中心（图片中心）
    center = (w // 2, h // 2)
    
    # 生成旋转矩阵：旋转中心、旋转角度（-45表示向左旋转45°）、缩放比例
    M = cv2.getRotationMatrix2D(center, -45, 1.0)
    
    # 计算旋转后的图片尺寸，避免内容被裁剪
    new_w = int(h * np.abs(M[0, 1]) + w * np.abs(M[0, 0]))
    new_h = int(h * np.abs(M[0, 0]) + w * np.abs(M[0, 1]))
    
    # 调整旋转矩阵的偏移量，让旋转后的图片居中
    M[0, 2] += (new_w - w) / 2
    M[1, 2] += (new_h - h) / 2
    
    # 执行旋转操作
    rotated_img = cv2.warpAffine(img, M, (new_w, new_h))
    
    # 显示和保存结果
    cv2.imwrite("turn left_45_left.png", rotated_img)
    
    cv2.waitKey(0)
    cv2.destroyAllWindows()

```

![](/home/leo/图片/截图/task_05.png)