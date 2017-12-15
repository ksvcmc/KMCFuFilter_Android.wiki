KMCFilter common接口

## 1. 参数配置
  为提升美颜和贴纸使用时效率，v1.0.7版本之后，新增以下接口，将预览分辨率、是否使用前置镜像的配置信息同步到KMCFilter中。    
  设置参数的方法和时机，可参考demo用法。

   + **setMirror**​

     ```java
     /**
          * set mirror is enabled front camear mirror
          * @param isMirror 是否开启了摄像头镜像
          */
         public void setMirror(boolean isMirror)
     ```

   + **setPreviewSize**​
     ```java
     /**
          * set preview size
          * @param width
          * @param height
          */
         public void setPreviewSize(int width, int height)
     ```
## 2. 其他接口
   
   ```java
    /**
     * 判断是否检测到人脸
     * @return 检测到的人脸个数，返回 0 代表没有检测到人脸
     */
   int isFaceDetected()
   ```

   ```java
    /**
     * 开启多人检测模式，最多可同时检测 8 张人脸
     * @param maxFaces 设置多人模式开启的人脸个数，最多支持 8 个
     * @return 上一次设置的人脸个数
     */
    public int setMaxFaces(int maxFaces) 
   ```