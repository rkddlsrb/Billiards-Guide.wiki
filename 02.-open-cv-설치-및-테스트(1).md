방학을 맞아 본격적으로 프로젝트를 시작하며, 안드로이드 프로젝트에 open cv 라이브러리를 추가하는 방법을 검색해보았다.

Android NDK + OpenCV 카메라 예제 및 프로젝트 생성방법(ndk-build 사용)
http://webnautes.tistory.com/923

위 사이트에 나와있는 방법처럼 안드로이드 프로젝트에 open cv 라이브러리를 추가하고, ndk build를 사용하여 화면을 인식하는 것으로

프로젝트 방향을 결정했다.

하지만 위 사이트에 나와있는 방법대로 예제를 테스트 해 본 결과 다음과 같은 에러가 발생했다.

E/AndroidRuntime: FATAL EXCEPTION: Thread-750
                  Process: com.example.kig.a3c, PID: 9790
                  CvException [org.opencv.core.CvException: /home/andreyk/OpenCV2/trunk/opencv_2.3.1.b2/modules/imgproc/src/color.cpp:3164: error: (-206) Unknown/unsupported color conversion code in function void cv::cvtColor(const cv::_InputArray&, const cv::_OutputArray&, int, int)
                  ]
                      at org.opencv.imgproc.Imgproc.cvtColor_0(Native Method)
                      at org.opencv.imgproc.Imgproc.cvtColor(Imgproc.java:2036)
                      at org.opencv.android.JavaCameraView$JavaCameraFrame.rgba(JavaCameraView.java:304)
                      at com.example.kig.a3c.MainActivity.onCameraFrame(MainActivity.java:126)
                      at org.opencv.android.CameraBridgeViewBase.deliverAndDrawFrame(CameraBridgeViewBase.java:393)
                      at org.opencv.android.JavaCameraView$CameraWorker.run(JavaCameraView.java:346)
                      at java.lang.Thread.run(Thread.java:841)

자바에서 c/c++ 을 사용하기 위해 만든 헤더파일과 main.cpp 파일에서 오류가 발생한 것으로 생각된다.