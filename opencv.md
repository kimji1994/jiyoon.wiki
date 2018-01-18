컴퓨터가 처리하는 이미지는 각 픽셀의 값을 나타내는 숫자의 행렬 형태로 표현됨 -> 이 값들을 처리하는것이 opencv를 사용해서 할 것!

C++ 사용 -> automatic memory management 가능해짐

MAT: 클래스, 이미지를 행렬로 담는 데이터 구조체
-matrix header (matrix에 대한 정보 -크기,저장방법,저장된 주소)
-pointer to the matrix containing pixel values
헤더는 자기 자신에 저장되있는 이미지에 대한 정보를 담는 곳이다. 예를들면 "이미지 크기", "이미지 포맷"같은것들 말이다. 그리고 데이터 포인터는 이미지 하나하나의 픽셀이 담겨있는 메모리 주소에대한 정보를 가지고 있는 곳이다.

Mat img = imread(const string& filename, int flags=CV_LOAD_IMAGE_COLOR)
  filename : 파일의 위치. 만약 파일의 이름만 있다면, c++파일과 같은 위치에 이미지 파일이 있어야 한다. 그렇치 않으면 파일의 모든 경로가 주어져야 한다.

픽셀당 8 bit 할당 ->즉 각 픽셀은 0-255값 가질수 ㅇㅇ
색 사용에 따라 채널 수 결정