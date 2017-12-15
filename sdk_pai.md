
### 1. 鉴权 
  SDK其他接口在鉴权通过后方可通过，鉴权所需token申请方法及接入步骤请参考[接入说明](https://github.com/ksvcmc/KMCFuFilter_Android/wiki/token_apply)

  鉴权函数如下:
```java
  /**
   * @param context
   * @param auth token
   * @param listener 注册结果的回调
   */
    void authorize(Context context, String token, AuthResultListener listener)；
```

鉴权结果回调:
```java
/**
     * authentication info<br/>
     * data class
     */
    public interface AuthResultListener {
        /**
         * 鉴权成功
         */
        void onSuccess();

        /**
         * 鉴权失败
         *
         * @param errCode 鉴权失败的错误码
         */
        void onFailure(int errCode);
    }
```

魔方鉴权返回的错误码列表如下:

|        名称    	 |       数值      |       含义      |
|------------------|:----------:|-------------------|
|AUTH_ERROR_WRONG_PARAMETER|1001|参数错误|
|AUTH_ERROR_TOKEN_NOT_MATCHED|1002|token跟包名不匹配|
|AUTH_ERROR_TOKEN_NOT_VALID|1003|token非法(不是有效的token)|
|AUTH_ERROR_KMCS_ERROR_UNKONWN|1004|KMCS鉴权服务器未知错误|
|AUTHORIZE_ERROR_FACTORY_ERROR|1005|第三方鉴权错误|
|AUTH_ERROR_UNKNOWN|1006|未知错误|
|AUTH_ERROR_TOKEN_EXPIRED|1007|token已过期|
|AUTH_ERROR_SERVICE_EXCEPTION|1008|服务器异常|
|AUTH_NETWORK_ERROR|1009|网络错误|

### 2. 贴纸相关接口

   + **拉取贴纸索引信息**  

     客户可以在控制台把贴纸放入一个group里面，sdk通过groupID进行拉取，相关函数为：

     ```java
     void fetchMaterials(final Context context, final String groupID, 
                         final FetchMaterialListener listener)；
     ```

      拉取成功后，资源索引文件，包括贴纸的下载地址，缩略图的下载地址，贴纸的手势ID,手势描述信息	 等，可以在此处设置UI相关信息。

   -  **查询贴纸是否已经下载到本地**   

     ```java
     boolean isMaterialDownloaded(Context context, KMCArMaterial material);
     ```

     ​


   - **下载贴纸**  

      贴纸资源大小不固定，大的可能几M，小的可能几十K,相关函数：

     ```java
     void downloadMaterial(final Context context, final KMCArMaterial material, 
                           final DownloadMaterialListener listener);
     ```

     ​


   - **显示贴纸**  

     贴纸下载完成后，创建KMCFitler实例，然后将KMCArMaterial设置给filter即可开始显示  

     ```java
     /**
      激活素材
      @param material        需要展示的素材
      */
     void startShowingMaterial(KMCArMaterial material);
     ```

### 3. 美颜相关接口

   + **滤镜**

     ```java
     /**
          * 滤镜
          * @param type
          *
          */
         void setFilterType(int type)
     ```

     支持的滤镜类型为:

     ```java
        public final static int FILTER_NATURE = 0;
         public final static int FILTER_DELTA = 1;
         public final static int FILTER_ELECTRIC = 2;
         public final static int FILTER_SLOWLIVED = 3;
         public final static int FILTER_TOKYO = 4;
         public final static int FILTER_WARM = 5;
     ```

   + **美白**

     ```java
     /**
          * 美白
          * @param level 当滤镜设置为美白滤镜 "nature" 时，该参数用于控制美白程度。
          *              当滤镜为其他风格化滤镜时, 该参数用于控制风格化程度。
          *              该参数取值为大于等于0的浮点数，0为无效果，1为默认效果，大于1为继续增强效果
          *              默认值1.0
          */
         void setFaceBeautyColorLevel(float level)
     ```

   + **磨皮**

     ```java
     /**
          * 磨皮
          * @param level 推荐取值范围为[0, 6]，0为无效果，对应7个不同的磨皮程度
          *              默认值5
          */
         void setFaceBeautyBlurLevel(float level)
     ```

   + **红润**

     ```java
     /**
          * 红润
          * @param level 该参数的推荐取值范围为[0, 1]，
          *              0为无效果，0.5为默认效果，大于1为继续增强效果
          *              默认值0.5
          */
         void setFaceBeautyRedLevel(float level)
     ```

   + **瘦脸**

     ```java
     /**
          * 用以控制脸大小, 受setFaceShapeLevel 影响。
          * @param level 该参数的推荐取值范围为[0, 1]。
          *              大于1为继续增强效果
          *              默认值1.0
          */
         void setFaceBeautyCheeckThin(float level)
     ```

   + **大眼**

     ```java
     /**
          * 用以控制眼睛大小，受setFaceShapeLevel 影响
          * @param level 该参数的推荐取值范围为[0, 1]。
          *              大于1为继续增强效果
          *              默认值1.0
          */
         void setFaceBeautyEnlargeEye(float level)
     ```

   + **脸型**

     ```java
     /**
          * 设置脸型
          * @param faceShape 支持四种基本脸型：女神、网红、自然、默认。
          *                  默认（3）、女神（0）、网红（1）、自然（2)
          *                  默认值3
          */
         public void setFaceShape(int faceShape)
     ```

     ```java
     /**
          * 设置脸型level,用以控制变化到指定基础脸型的程度。
          * @param level 该参数的取值范围为[0, 1],
          *              0为无效果，即关闭美型，1为指定脸型
          */
         void setFaceShapeLevel(float level)
     ```

### 3. 新增接口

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

