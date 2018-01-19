cv_bridge (패키지): Opencv의 이미지 데이터 타입 cv::Mat 와 ROS의 이미지 메시지 sensor_msgs/Image를 서로 변환하기위한 API 제공
image_geometry (패키지): 캘리브레이션 위함

<웹캠 설치>
usb_cam(패키지) ->usb_cam_node(노드)포함 

ROS 이미지 획득 (토픽 서브스크라이브) -> cv_bridge 사용해 Opencv 타입 변환 -> edge detection 등 하고 -> 다시 ROS타입 변환해 토픽 퍼블리시



