## Support status

Version: `248745f0cdb30c4d95fc87b12b969847fa21a747` (2021/07/05)

|Suuported|mehod_name|arg_types|reason|
|:--|:--|:--|:--|
|False|cv::AKAZE::create|AKAZE_DescriptorType,int,int,float,int,int,KAZE_DiffusivityType|retval type is not supported: Ptr<AKAZE>|
|False|cv::AgastFeatureDetector::create|int,bool,AgastFeatureDetector_DetectorType|retval type is not supported: Ptr<AgastFeatureDetector>|
|False|cv::BFMatcher::create|int,bool|retval type is not supported: Ptr<BFMatcher>|
|False|cv::BRISK::create|int,int,float|retval type is not supported: Ptr<BRISK>|
|False|cv::BRISK::create|vector_float,vector_int,float,float,vector_int|retval type is not supported: Ptr<BRISK>|
|False|cv::BRISK::create|int,int,vector_float,vector_int,float,float,vector_int|retval type is not supported: Ptr<BRISK>|
|False|cv::CamShift|Mat,Rect,TermCriteria|output argument type is not supported: window Rect|
|False|cv::CamShift|UMat,Rect,TermCriteria|input argument type is not supported: probImage UMat|
|True|cv::Canny|Mat,Mat,double,double,int,bool||
|False|cv::Canny|UMat,UMat,double,double,int,bool|input argument type is not supported: image UMat|
|True|cv::Canny|Mat,Mat,Mat,double,double,bool||
|False|cv::Canny|UMat,UMat,UMat,double,double,bool|input argument type is not supported: dx UMat|
|True|cv::CascadeClassifier::convert|String,String||
|False|cv::DISOpticalFlow::create|int|retval type is not supported: Ptr<DISOpticalFlow>|
|False|cv::DescriptorMatcher::create|String|retval type is not supported: Ptr<DescriptorMatcher>|
|False|cv::DescriptorMatcher::create|DescriptorMatcher_MatcherType|retval type is not supported: Ptr<DescriptorMatcher>|
|False|cv::wrapperEMD|Mat,Mat,int,Mat,Ptr<float>,Mat|input argument type is not supported: lowerBound Ptr<float>|
|False|cv::wrapperEMD|UMat,UMat,int,UMat,Ptr<float>,UMat|input argument type is not supported: signature1 UMat|
|False|cv::FarnebackOpticalFlow::create|int,double,bool,int,int,int,double,int|retval type is not supported: Ptr<FarnebackOpticalFlow>|
|False|cv::FastFeatureDetector::create|int,bool,FastFeatureDetector_DetectorType|retval type is not supported: Ptr<FastFeatureDetector>|
|False|cv::FlannBasedMatcher::create||retval type is not supported: Ptr<FlannBasedMatcher>|
|False|cv::GFTTDetector::create|int,double,double,int,bool,double|retval type is not supported: Ptr<GFTTDetector>|
|False|cv::GFTTDetector::create|int,double,double,int,int,bool,double|retval type is not supported: Ptr<GFTTDetector>|
|True|cv::GaussianBlur|Mat,Mat,Size,double,double,int||
|False|cv::GaussianBlur|UMat,UMat,Size,double,double,int|input argument type is not supported: src UMat|
|False|cv::HOGDescriptor::getDaimlerPeopleDetector||retval type is not supported: std::vector<float>|
|False|cv::HOGDescriptor::getDefaultPeopleDetector||retval type is not supported: std::vector<float>|
|True|cv::HoughCircles|Mat,Mat,int,double,double,double,double,int,int||
|False|cv::HoughCircles|UMat,UMat,int,double,double,double,double,int,int|input argument type is not supported: image UMat|
|True|cv::HoughLines|Mat,Mat,double,double,int,double,double,double,double||
|False|cv::HoughLines|UMat,UMat,double,double,int,double,double,double,double|input argument type is not supported: image UMat|
|True|cv::HoughLinesP|Mat,Mat,double,double,int,double,double||
|False|cv::HoughLinesP|UMat,UMat,double,double,int,double,double|input argument type is not supported: image UMat|
|False|cv::HoughLinesPointSet|Mat,Mat,int,int,double,double,double,double,double,double|too many mandatory arguments: 10|
|False|cv::HoughLinesPointSet|UMat,UMat,int,int,double,double,double,double,double,double|input argument type is not supported: _point UMat|
|False|cv::HuMoments|Moments,Mat|input argument type is not supported: m Moments|
|False|cv::HuMoments|Moments,UMat|input argument type is not supported: m Moments|
|False|cv::KAZE::create|bool,bool,float,int,int,KAZE_DiffusivityType|retval type is not supported: Ptr<KAZE>|
|False|cv::KeyPoint::convert|vector_KeyPoint,vector_Point2f,vector_int|input argument type is not supported: keypoints vector_KeyPoint|
|False|cv::KeyPoint::convert|vector_Point2f,vector_KeyPoint,float,float,int,int|input argument type is not supported: points2f vector_Point2f|
|False|cv::KeyPoint::overlap|KeyPoint,KeyPoint|input argument type is not supported: kp1 KeyPoint|
|True|cv::LUT|Mat,Mat,Mat||
|False|cv::LUT|UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::Laplacian|Mat,Mat,int,int,double,double,int||
|False|cv::Laplacian|UMat,UMat,int,int,double,double,int|input argument type is not supported: src UMat|
|False|cv::MSER::create|int,int,int,double,double,int,double,double,int|retval type is not supported: Ptr<MSER>|
|True|cv::Mahalanobis|Mat,Mat,Mat||
|False|cv::Mahalanobis|UMat,UMat,UMat|input argument type is not supported: v1 UMat|
|False|cv::ORB::create|int,float,int,int,int,int,ORB_ScoreType,int,int|retval type is not supported: Ptr<ORB>|
|True|cv::PCABackProject|Mat,Mat,Mat,Mat||
|False|cv::PCABackProject|UMat,UMat,UMat,UMat|input argument type is not supported: data UMat|
|True|cv::PCACompute|Mat,Mat,Mat,int||
|False|cv::PCACompute|UMat,UMat,UMat,int|input argument type is not supported: data UMat|
|True|cv::PCACompute|Mat,Mat,Mat,double||
|False|cv::PCACompute|UMat,UMat,UMat,double|input argument type is not supported: data UMat|
|True|cv::PCACompute|Mat,Mat,Mat,Mat,int||
|False|cv::PCACompute|UMat,UMat,UMat,UMat,int|input argument type is not supported: data UMat|
|True|cv::PCACompute|Mat,Mat,Mat,Mat,double||
|False|cv::PCACompute|UMat,UMat,UMat,UMat,double|input argument type is not supported: data UMat|
|True|cv::PCAProject|Mat,Mat,Mat,Mat||
|False|cv::PCAProject|UMat,UMat,UMat,UMat|input argument type is not supported: data UMat|
|True|cv::PSNR|Mat,Mat,double||
|False|cv::PSNR|UMat,UMat,double|input argument type is not supported: src1 UMat|
|False|cv::RQDecomp3x3|Mat,Mat,Mat,Mat,Mat,Mat|retval type is not supported: Vec3d|
|False|cv::RQDecomp3x3|UMat,UMat,UMat,UMat,UMat,UMat|retval type is not supported: Vec3d|
|True|cv::Rodrigues|Mat,Mat,Mat||
|False|cv::Rodrigues|UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::SVBackSubst|Mat,Mat,Mat,Mat,Mat||
|False|cv::SVBackSubst|UMat,UMat,UMat,UMat,UMat|input argument type is not supported: w UMat|
|True|cv::SVDecomp|Mat,Mat,Mat,Mat,int||
|False|cv::SVDecomp|UMat,UMat,UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::Scharr|Mat,Mat,int,int,int,double,double,int||
|False|cv::Scharr|UMat,UMat,int,int,int,double,double,int|input argument type is not supported: src UMat|
|False|cv::SimpleBlobDetector::create|SimpleBlobDetector_Params|retval type is not supported: Ptr<SimpleBlobDetector>|
|True|cv::Sobel|Mat,Mat,int,int,int,int,double,double,int||
|False|cv::Sobel|UMat,UMat,int,int,int,int,double,double,int|input argument type is not supported: src UMat|
|False|cv::SparsePyrLKOpticalFlow::create|Size,int,TermCriteria,int,double|retval type is not supported: Ptr<SparsePyrLKOpticalFlow>|
|False|cv::StereoBM::create|int,int|retval type is not supported: Ptr<StereoBM>|
|False|cv::StereoSGBM::create|int,int,int,int,int,int,int,int,int,int,int|retval type is not supported: Ptr<StereoSGBM>|
|False|cv::Stitcher::create|Mode|retval type is not supported: Ptr<Stitcher>|
|False|cv::VariationalRefinement::create||retval type is not supported: Ptr<VariationalRefinement>|
|False|cv::VideoWriter::fourcc|char,char,char,char|input argument type is not supported: c1 char|
|True|cv::absdiff|Mat,Mat,Mat||
|False|cv::absdiff|UMat,UMat,UMat|input argument type is not supported: src1 UMat|
|True|cv::accumulate|Mat,Mat,Mat||
|False|cv::accumulate|UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::accumulateProduct|Mat,Mat,Mat,Mat||
|False|cv::accumulateProduct|UMat,UMat,UMat,UMat|input argument type is not supported: src1 UMat|
|True|cv::accumulateSquare|Mat,Mat,Mat||
|False|cv::accumulateSquare|UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::accumulateWeighted|Mat,Mat,double,Mat||
|False|cv::accumulateWeighted|UMat,UMat,double,UMat|input argument type is not supported: src UMat|
|True|cv::adaptiveThreshold|Mat,Mat,double,int,int,int,double||
|False|cv::adaptiveThreshold|UMat,UMat,double,int,int,int,double|input argument type is not supported: src UMat|
|True|cv::add|Mat,Mat,Mat,Mat,int||
|False|cv::add|UMat,UMat,UMat,UMat,int|input argument type is not supported: src1 UMat|
|True|cv::addText|Mat,String,Point,String,int,Scalar,int,int,int||
|True|cv::addText|Mat,String,Point,String,int,Scalar,int,int,int||
|True|cv::addWeighted|Mat,double,Mat,double,double,Mat,int||
|False|cv::addWeighted|UMat,double,UMat,double,double,UMat,int|input argument type is not supported: src1 UMat|
|True|cv::applyColorMap|Mat,Mat,int||
|False|cv::applyColorMap|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::applyColorMap|Mat,Mat,Mat||
|False|cv::applyColorMap|UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::approxPolyDP|Mat,Mat,double,bool||
|False|cv::approxPolyDP|UMat,UMat,double,bool|input argument type is not supported: curve UMat|
|True|cv::arcLength|Mat,bool||
|False|cv::arcLength|UMat,bool|input argument type is not supported: curve UMat|
|True|cv::arrowedLine|Mat,Point,Point,Scalar,int,int,int,double||
|False|cv::arrowedLine|UMat,Point,Point,Scalar,int,int,int,double|input argument type is not supported: img UMat|
|True|cv::batchDistance|Mat,Mat,Mat,int,Mat,int,int,Mat,int,bool||
|False|cv::batchDistance|UMat,UMat,UMat,int,UMat,int,int,UMat,int,bool|input argument type is not supported: src1 UMat|
|True|cv::bilateralFilter|Mat,Mat,int,double,double,int||
|False|cv::bilateralFilter|UMat,UMat,int,double,double,int|input argument type is not supported: src UMat|
|True|cv::bindTest1|int,Point,int*,int,RNG*,double||
|True|cv::bindTest2|int||
|True|cv::bindTest3|int||
|True|cv::bindTest4|int,Point||
|True|cv::bindTest5|int,Point,int*||
|True|cv::bindTest6|int,Point,int*||
|True|cv::bindTest_InOut_Mat|Mat||
|True|cv::bindTest_InOut_Mat|Mat||
|True|cv::bindTest_InOut_Point|Point||
|True|cv::bindTest_InOut_Point2f|Point2f||
|True|cv::bindTest_InOut_RotatedRect|RotatedRect||
|True|cv::bindTest_InOut_Size|Size||
|True|cv::bindTest_InOut_Size2f|Size2f||
|True|cv::bindTest_InOut_bool|bool||
|True|cv::bindTest_InOut_double|double||
|True|cv::bindTest_InOut_float|float||
|True|cv::bindTest_InOut_int|int||
|True|cv::bindTest_InOut_size_t|size_t||
|True|cv::bindTest_InOut_uchar|uchar||
|True|cv::bindTest_InOut_vector_Point|vector_Point||
|True|cv::bindTest_Out_intp|int*||
|True|cv::bindTest_overload|Point,Point,double||
|True|cv::bindTest_overload|RotatedRect||
|True|cv::bitwise_and|Mat,Mat,Mat,Mat||
|False|cv::bitwise_and|UMat,UMat,UMat,UMat|input argument type is not supported: src1 UMat|
|True|cv::bitwise_not|Mat,Mat,Mat||
|False|cv::bitwise_not|UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::bitwise_or|Mat,Mat,Mat,Mat||
|False|cv::bitwise_or|UMat,UMat,UMat,UMat|input argument type is not supported: src1 UMat|
|True|cv::bitwise_xor|Mat,Mat,Mat,Mat||
|False|cv::bitwise_xor|UMat,UMat,UMat,UMat|input argument type is not supported: src1 UMat|
|True|cv::blur|Mat,Mat,Size,Point,int||
|False|cv::blur|UMat,UMat,Size,Point,int|input argument type is not supported: src UMat|
|True|cv::borderInterpolate|int,int,int||
|False|cv::boundingRect|Mat|retval type is not supported: Rect|
|False|cv::boundingRect|UMat|retval type is not supported: Rect|
|True|cv::boxFilter|Mat,Mat,int,Size,Point,bool,int||
|False|cv::boxFilter|UMat,UMat,int,Size,Point,bool,int|input argument type is not supported: src UMat|
|True|cv::boxPoints|RotatedRect,Mat||
|False|cv::boxPoints|RotatedRect,UMat|input argument type is not supported: points UMat|
|True|cv::buildOpticalFlowPyramid|Mat,vector_Mat,Size,int,bool,int,int,bool||
|False|cv::buildOpticalFlowPyramid|UMat,vector_UMat,Size,int,bool,int,int,bool|input argument type is not supported: img UMat|
|False|cv::calcBackProject|vector_Mat,vector_int,Mat,Mat,vector_float,double|input argument type is not supported: ranges vector_float|
|False|cv::calcBackProject|vector_UMat,vector_int,UMat,UMat,vector_float,double|input argument type is not supported: images vector_UMat|
|True|cv::calcCovarMatrix|Mat,Mat,Mat,int,int||
|False|cv::calcCovarMatrix|UMat,UMat,UMat,int,int|input argument type is not supported: samples UMat|
|False|cv::calcHist|vector_Mat,vector_int,Mat,Mat,vector_int,vector_float,bool|input argument type is not supported: ranges vector_float|
|False|cv::calcHist|vector_UMat,vector_int,UMat,UMat,vector_int,vector_float,bool|input argument type is not supported: images vector_UMat|
|False|cv::calcOpticalFlowFarneback|Mat,Mat,Mat,double,int,int,int,int,double,int|too many mandatory arguments: 10|
|False|cv::calcOpticalFlowFarneback|UMat,UMat,UMat,double,int,int,int,int,double,int|input argument type is not supported: prev UMat|
|False|cv::calcOpticalFlowPyrLK|Mat,Mat,Mat,Mat,Mat,Mat,Size,int,TermCriteria,int,double|input argument type is not supported: criteria TermCriteria|
|False|cv::calcOpticalFlowPyrLK|UMat,UMat,UMat,UMat,UMat,UMat,Size,int,TermCriteria,int,double|input argument type is not supported: prevImg UMat|
|False|cv::calibrateCamera|vector_Mat,vector_Mat,Size,Mat,Mat,vector_Mat,vector_Mat,int,TermCriteria|input argument type is not supported: criteria TermCriteria|
|False|cv::calibrateCamera|vector_UMat,vector_UMat,Size,UMat,UMat,vector_UMat,vector_UMat,int,TermCriteria|input argument type is not supported: objectPoints vector_UMat|
|False|cv::calibrateCamera|vector_Mat,vector_Mat,Size,Mat,Mat,vector_Mat,vector_Mat,Mat,Mat,Mat,int,TermCriteria|input argument type is not supported: criteria TermCriteria|
|False|cv::calibrateCamera|vector_UMat,vector_UMat,Size,UMat,UMat,vector_UMat,vector_UMat,UMat,UMat,UMat,int,TermCriteria|input argument type is not supported: objectPoints vector_UMat|
|False|cv::calibrateCameraRO|vector_Mat,vector_Mat,Size,int,Mat,Mat,vector_Mat,vector_Mat,Mat,int,TermCriteria|input argument type is not supported: criteria TermCriteria|
|False|cv::calibrateCameraRO|vector_UMat,vector_UMat,Size,int,UMat,UMat,vector_UMat,vector_UMat,UMat,int,TermCriteria|input argument type is not supported: objectPoints vector_UMat|
|False|cv::calibrateCameraRO|vector_Mat,vector_Mat,Size,int,Mat,Mat,vector_Mat,vector_Mat,Mat,Mat,Mat,Mat,Mat,int,TermCriteria|input argument type is not supported: criteria TermCriteria|
|False|cv::calibrateCameraRO|vector_UMat,vector_UMat,Size,int,UMat,UMat,vector_UMat,vector_UMat,UMat,UMat,UMat,UMat,UMat,int,TermCriteria|input argument type is not supported: objectPoints vector_UMat|
|False|cv::calibrateHandEye|vector_Mat,vector_Mat,vector_Mat,vector_Mat,Mat,Mat,HandEyeCalibrationMethod|input argument type is not supported: method HandEyeCalibrationMethod|
|False|cv::calibrateHandEye|vector_UMat,vector_UMat,vector_UMat,vector_UMat,UMat,UMat,HandEyeCalibrationMethod|input argument type is not supported: R_gripper2base vector_UMat|
|False|cv::calibrationMatrixValues|Mat,Size,double,double,double,double,double,Point2d,double|input argument type is not supported: principalPoint Point2d|
|False|cv::calibrationMatrixValues|UMat,Size,double,double,double,double,double,Point2d,double|input argument type is not supported: cameraMatrix UMat|
|True|cv::cartToPolar|Mat,Mat,Mat,Mat,bool||
|False|cv::cartToPolar|UMat,UMat,UMat,UMat,bool|input argument type is not supported: x UMat|
|True|cv::checkChessboard|Mat,Size||
|False|cv::checkChessboard|UMat,Size|input argument type is not supported: img UMat|
|True|cv::checkHardwareSupport|int||
|False|cv::checkRange|Mat,bool,Point*,double,double|input argument type is not supported: pos Point*|
|False|cv::checkRange|UMat,bool,Point*,double,double|input argument type is not supported: a UMat|
|True|cv::circle|Mat,Point,int,Scalar,int,int,int||
|False|cv::circle|UMat,Point,int,Scalar,int,int,int|input argument type is not supported: img UMat|
|True|cv::clipLine|Rect,Point,Point||
|True|cv::colorChange|Mat,Mat,Mat,float,float,float||
|False|cv::colorChange|UMat,UMat,UMat,float,float,float|input argument type is not supported: src UMat|
|True|cv::compare|Mat,Mat,Mat,int||
|False|cv::compare|UMat,UMat,UMat,int|input argument type is not supported: src1 UMat|
|True|cv::compareHist|Mat,Mat,int||
|False|cv::compareHist|UMat,UMat,int|input argument type is not supported: H1 UMat|
|True|cv::completeSymm|Mat,bool||
|False|cv::completeSymm|UMat,bool|input argument type is not supported: m UMat|
|True|cv::composeRT|Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat||
|False|cv::composeRT|UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat|input argument type is not supported: rvec1 UMat|
|True|cv::computeCorrespondEpilines|Mat,int,Mat,Mat||
|False|cv::computeCorrespondEpilines|UMat,int,UMat,UMat|input argument type is not supported: points UMat|
|True|cv::computeECC|Mat,Mat,Mat||
|False|cv::computeECC|UMat,UMat,UMat|input argument type is not supported: templateImage UMat|
|True|cv::connectedComponents|Mat,Mat,int,int||
|False|cv::connectedComponents|UMat,UMat,int,int|input argument type is not supported: image UMat|
|True|cv::connectedComponents|Mat,Mat,int,int,int||
|False|cv::connectedComponents|UMat,UMat,int,int,int|input argument type is not supported: image UMat|
|True|cv::connectedComponentsWithStats|Mat,Mat,Mat,Mat,int,int||
|False|cv::connectedComponentsWithStats|UMat,UMat,UMat,UMat,int,int|input argument type is not supported: image UMat|
|True|cv::connectedComponentsWithStats|Mat,Mat,Mat,Mat,int,int,int||
|False|cv::connectedComponentsWithStats|UMat,UMat,UMat,UMat,int,int,int|input argument type is not supported: image UMat|
|True|cv::contourArea|Mat,bool||
|False|cv::contourArea|UMat,bool|input argument type is not supported: contour UMat|
|True|cv::convertFp16|Mat,Mat||
|False|cv::convertFp16|UMat,UMat|input argument type is not supported: src UMat|
|True|cv::convertMaps|Mat,Mat,Mat,Mat,int,bool||
|False|cv::convertMaps|UMat,UMat,UMat,UMat,int,bool|input argument type is not supported: map1 UMat|
|True|cv::convertPointsFromHomogeneous|Mat,Mat||
|False|cv::convertPointsFromHomogeneous|UMat,UMat|input argument type is not supported: src UMat|
|True|cv::convertPointsToHomogeneous|Mat,Mat||
|False|cv::convertPointsToHomogeneous|UMat,UMat|input argument type is not supported: src UMat|
|True|cv::convertScaleAbs|Mat,Mat,double,double||
|False|cv::convertScaleAbs|UMat,UMat,double,double|input argument type is not supported: src UMat|
|True|cv::convexHull|Mat,Mat,bool,bool||
|False|cv::convexHull|UMat,UMat,bool,bool|input argument type is not supported: points UMat|
|True|cv::convexityDefects|Mat,Mat,Mat||
|False|cv::convexityDefects|UMat,UMat,UMat|input argument type is not supported: contour UMat|
|True|cv::copyMakeBorder|Mat,Mat,int,int,int,int,int,Scalar||
|False|cv::copyMakeBorder|UMat,UMat,int,int,int,int,int,Scalar|input argument type is not supported: src UMat|
|True|cv::copyTo|Mat,Mat,Mat||
|False|cv::copyTo|UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::cornerEigenValsAndVecs|Mat,Mat,int,int,int||
|False|cv::cornerEigenValsAndVecs|UMat,UMat,int,int,int|input argument type is not supported: src UMat|
|True|cv::cornerHarris|Mat,Mat,int,int,double,int||
|False|cv::cornerHarris|UMat,UMat,int,int,double,int|input argument type is not supported: src UMat|
|True|cv::cornerMinEigenVal|Mat,Mat,int,int,int||
|False|cv::cornerMinEigenVal|UMat,UMat,int,int,int|input argument type is not supported: src UMat|
|False|cv::cornerSubPix|Mat,Mat,Size,Size,TermCriteria|input argument type is not supported: criteria TermCriteria|
|False|cv::cornerSubPix|UMat,UMat,Size,Size,TermCriteria|input argument type is not supported: image UMat|
|True|cv::correctMatches|Mat,Mat,Mat,Mat,Mat||
|False|cv::correctMatches|UMat,UMat,UMat,UMat,UMat|input argument type is not supported: F UMat|
|True|cv::countNonZero|Mat||
|False|cv::countNonZero|UMat|input argument type is not supported: src UMat|
|False|cv::createAffineTransformer|bool|retval type is not supported: Ptr<AffineTransformer>|
|False|cv::createAlignMTB|int,int,bool|retval type is not supported: Ptr<AlignMTB>|
|False|cv::createBackgroundSubtractorKNN|int,double,bool|retval type is not supported: Ptr<BackgroundSubtractorKNN>|
|False|cv::createBackgroundSubtractorMOG2|int,double,bool|retval type is not supported: Ptr<BackgroundSubtractorMOG2>|
|False|cv::createCLAHE|double,Size|retval type is not supported: Ptr<CLAHE>|
|False|cv::createCalibrateDebevec|int,float,bool|retval type is not supported: Ptr<CalibrateDebevec>|
|False|cv::createCalibrateRobertson|int,float|retval type is not supported: Ptr<CalibrateRobertson>|
|False|cv::createChiHistogramCostExtractor|int,float|retval type is not supported: Ptr<HistogramCostExtractor>|
|False|cv::createEMDHistogramCostExtractor|int,int,float|retval type is not supported: Ptr<HistogramCostExtractor>|
|False|cv::createEMDL1HistogramCostExtractor|int,float|retval type is not supported: Ptr<HistogramCostExtractor>|
|False|cv::createGeneralizedHoughBallard||retval type is not supported: Ptr<GeneralizedHoughBallard>|
|False|cv::createGeneralizedHoughGuil||retval type is not supported: Ptr<GeneralizedHoughGuil>|
|True|cv::createHanningWindow|Mat,Size,int||
|False|cv::createHanningWindow|UMat,Size,int|input argument type is not supported: dst UMat|
|False|cv::createHausdorffDistanceExtractor|int,float|retval type is not supported: Ptr<HausdorffDistanceExtractor>|
|False|cv::createLineSegmentDetector|int,double,double,double,double,double,double,int|retval type is not supported: Ptr<LineSegmentDetector>|
|False|cv::createMergeDebevec||retval type is not supported: Ptr<MergeDebevec>|
|False|cv::createMergeMertens|float,float,float|retval type is not supported: Ptr<MergeMertens>|
|False|cv::createMergeRobertson||retval type is not supported: Ptr<MergeRobertson>|
|False|cv::createNormHistogramCostExtractor|int,int,float|retval type is not supported: Ptr<HistogramCostExtractor>|
|False|cv::createShapeContextDistanceExtractor|int,int,float,float,int,Ptr<HistogramCostExtractor>,Ptr<ShapeTransformer>|retval type is not supported: Ptr<ShapeContextDistanceExtractor>|
|False|cv::createThinPlateSplineShapeTransformer|double|retval type is not supported: Ptr<ThinPlateSplineShapeTransformer>|
|False|cv::createTonemap|float|retval type is not supported: Ptr<Tonemap>|
|False|cv::createTonemapDrago|float,float,float|retval type is not supported: Ptr<TonemapDrago>|
|False|cv::createTonemapMantiuk|float,float,float|retval type is not supported: Ptr<TonemapMantiuk>|
|False|cv::createTonemapReinhard|float,float,float,float|retval type is not supported: Ptr<TonemapReinhard>|
|True|cv::cubeRoot|float||
|True|cv::cvtColor|Mat,Mat,int,int||
|False|cv::cvtColor|UMat,UMat,int,int|input argument type is not supported: src UMat|
|True|cv::cvtColorTwoPlane|Mat,Mat,Mat,int||
|False|cv::cvtColorTwoPlane|UMat,UMat,UMat,int|input argument type is not supported: src1 UMat|
|True|cv::dct|Mat,Mat,int||
|False|cv::dct|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::decolor|Mat,Mat,Mat||
|False|cv::decolor|UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::decomposeEssentialMat|Mat,Mat,Mat,Mat||
|False|cv::decomposeEssentialMat|UMat,UMat,UMat,UMat|input argument type is not supported: E UMat|
|True|cv::decomposeHomographyMat|Mat,Mat,vector_Mat,vector_Mat,vector_Mat||
|False|cv::decomposeHomographyMat|UMat,UMat,vector_UMat,vector_UMat,vector_UMat|input argument type is not supported: H UMat|
|True|cv::decomposeProjectionMatrix|Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat||
|False|cv::decomposeProjectionMatrix|UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat|input argument type is not supported: projMatrix UMat|
|True|cv::demosaicing|Mat,Mat,int,int||
|False|cv::demosaicing|UMat,UMat,int,int|input argument type is not supported: src UMat|
|True|cv::denoise_TVL1|vector_Mat,Mat,double,int||
|True|cv::denoise_TVL1|vector_Mat,Mat,double,int||
|True|cv::destroyAllWindows|||
|True|cv::destroyWindow|String||
|True|cv::detailEnhance|Mat,Mat,float,float||
|False|cv::detailEnhance|UMat,UMat,float,float|input argument type is not supported: src UMat|
|True|cv::determinant|Mat||
|False|cv::determinant|UMat|input argument type is not supported: mtx UMat|
|True|cv::dft|Mat,Mat,int,int||
|False|cv::dft|UMat,UMat,int,int|input argument type is not supported: src UMat|
|True|cv::dilate|Mat,Mat,Mat,Point,int,int,Scalar||
|False|cv::dilate|UMat,UMat,UMat,Point,int,int,Scalar|input argument type is not supported: src UMat|
|True|cv::displayOverlay|String,String,int||
|True|cv::displayStatusBar|String,String,int||
|True|cv::distanceTransform|Mat,Mat,int,int,int||
|False|cv::distanceTransform|UMat,UMat,int,int,int|input argument type is not supported: src UMat|
|True|cv::distanceTransform|Mat,Mat,Mat,int,int,int||
|False|cv::distanceTransform|UMat,UMat,UMat,int,int,int|input argument type is not supported: src UMat|
|True|cv::divide|Mat,Mat,Mat,double,int||
|False|cv::divide|UMat,UMat,UMat,double,int|input argument type is not supported: src1 UMat|
|True|cv::divide|double,Mat,Mat,int||
|False|cv::divide|double,UMat,UMat,int|input argument type is not supported: src2 UMat|
|True|cv::drawChessboardCorners|Mat,Size,Mat,bool||
|False|cv::drawChessboardCorners|UMat,Size,UMat,bool|input argument type is not supported: image UMat|
|True|cv::drawContours|Mat,vector_Mat,int,Scalar,int,int,Mat,int,Point||
|False|cv::drawContours|UMat,vector_UMat,int,Scalar,int,int,UMat,int,Point|input argument type is not supported: image UMat|
|True|cv::drawFrameAxes|Mat,Mat,Mat,Mat,Mat,float,int||
|False|cv::drawFrameAxes|UMat,UMat,UMat,UMat,UMat,float,int|input argument type is not supported: image UMat|
|False|cv::drawKeypoints|Mat,vector_KeyPoint,Mat,Scalar,DrawMatchesFlags|input argument type is not supported: keypoints vector_KeyPoint|
|False|cv::drawKeypoints|UMat,vector_KeyPoint,UMat,Scalar,DrawMatchesFlags|input argument type is not supported: image UMat|
|True|cv::drawMarker|Mat,Point,Scalar,int,int,int,int||
|False|cv::drawMarker|UMat,Point,Scalar,int,int,int,int|input argument type is not supported: img UMat|
|False|cv::drawMatches|Mat,vector_KeyPoint,Mat,vector_KeyPoint,vector_DMatch,Mat,Scalar,Scalar,vector_char,DrawMatchesFlags|input argument type is not supported: keypoints1 vector_KeyPoint|
|False|cv::drawMatches|UMat,vector_KeyPoint,UMat,vector_KeyPoint,vector_DMatch,UMat,Scalar,Scalar,vector_char,DrawMatchesFlags|input argument type is not supported: img1 UMat|
|False|cv::drawMatches|Mat,vector_KeyPoint,Mat,vector_KeyPoint,vector_vector_DMatch,Mat,Scalar,Scalar,vector_vector_char,DrawMatchesFlags|input argument type is not supported: keypoints1 vector_KeyPoint|
|False|cv::drawMatches|UMat,vector_KeyPoint,UMat,vector_KeyPoint,vector_vector_DMatch,UMat,Scalar,Scalar,vector_vector_char,DrawMatchesFlags|input argument type is not supported: img1 UMat|
|True|cv::edgePreservingFilter|Mat,Mat,int,float,float||
|False|cv::edgePreservingFilter|UMat,UMat,int,float,float|input argument type is not supported: src UMat|
|True|cv::eigen|Mat,Mat,Mat||
|False|cv::eigen|UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::eigenNonSymmetric|Mat,Mat,Mat||
|False|cv::eigenNonSymmetric|UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::ellipse|Mat,Point,Size,double,double,double,Scalar,int,int,int||
|False|cv::ellipse|UMat,Point,Size,double,double,double,Scalar,int,int,int|input argument type is not supported: img UMat|
|True|cv::ellipse|Mat,RotatedRect,Scalar,int,int||
|False|cv::ellipse|UMat,RotatedRect,Scalar,int,int|input argument type is not supported: img UMat|
|True|cv::ellipse2Poly|Point,Size,int,int,int,int,vector_Point||
|True|cv::equalizeHist|Mat,Mat||
|False|cv::equalizeHist|UMat,UMat|input argument type is not supported: src UMat|
|True|cv::erode|Mat,Mat,Mat,Point,int,int,Scalar||
|False|cv::erode|UMat,UMat,UMat,Point,int,int,Scalar|input argument type is not supported: src UMat|
|False|cv::estimateAffine2D|Mat,Mat,Mat,int,double,size_t,double,size_t|retval type is not supported: cv::Mat|
|False|cv::estimateAffine2D|UMat,UMat,UMat,int,double,size_t,double,size_t|retval type is not supported: cv::Mat|
|True|cv::estimateAffine3D|Mat,Mat,Mat,Mat,double,double||
|False|cv::estimateAffine3D|UMat,UMat,UMat,UMat,double,double|input argument type is not supported: src UMat|
|False|cv::estimateAffinePartial2D|Mat,Mat,Mat,int,double,size_t,double,size_t|retval type is not supported: cv::Mat|
|False|cv::estimateAffinePartial2D|UMat,UMat,UMat,int,double,size_t,double,size_t|retval type is not supported: cv::Mat|
|True|cv::exp|Mat,Mat||
|False|cv::exp|UMat,UMat|input argument type is not supported: src UMat|
|True|cv::extractChannel|Mat,Mat,int||
|False|cv::extractChannel|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::fastAtan2|float,float||
|True|cv::fastNlMeansDenoising|Mat,Mat,float,int,int||
|False|cv::fastNlMeansDenoising|UMat,UMat,float,int,int|input argument type is not supported: src UMat|
|False|cv::fastNlMeansDenoising|Mat,Mat,vector_float,int,int,int|input argument type is not supported: h vector_float|
|False|cv::fastNlMeansDenoising|UMat,UMat,vector_float,int,int,int|input argument type is not supported: src UMat|
|True|cv::fastNlMeansDenoisingColored|Mat,Mat,float,float,int,int||
|False|cv::fastNlMeansDenoisingColored|UMat,UMat,float,float,int,int|input argument type is not supported: src UMat|
|True|cv::fastNlMeansDenoisingColoredMulti|vector_Mat,Mat,int,int,float,float,int,int||
|False|cv::fastNlMeansDenoisingColoredMulti|vector_UMat,UMat,int,int,float,float,int,int|input argument type is not supported: srcImgs vector_UMat|
|True|cv::fastNlMeansDenoisingMulti|vector_Mat,Mat,int,int,float,int,int||
|False|cv::fastNlMeansDenoisingMulti|vector_UMat,UMat,int,int,float,int,int|input argument type is not supported: srcImgs vector_UMat|
|False|cv::fastNlMeansDenoisingMulti|vector_Mat,Mat,int,int,vector_float,int,int,int|input argument type is not supported: h vector_float|
|False|cv::fastNlMeansDenoisingMulti|vector_UMat,UMat,int,int,vector_float,int,int,int|input argument type is not supported: srcImgs vector_UMat|
|True|cv::fillConvexPoly|Mat,Mat,Scalar,int,int||
|False|cv::fillConvexPoly|UMat,UMat,Scalar,int,int|input argument type is not supported: img UMat|
|True|cv::fillPoly|Mat,vector_Mat,Scalar,int,int,Point||
|False|cv::fillPoly|UMat,vector_UMat,Scalar,int,int,Point|input argument type is not supported: img UMat|
|True|cv::filter2D|Mat,Mat,int,Mat,Point,double,int||
|False|cv::filter2D|UMat,UMat,int,UMat,Point,double,int|input argument type is not supported: src UMat|
|True|cv::filterHomographyDecompByVisibleRefpoints|vector_Mat,vector_Mat,Mat,Mat,Mat,Mat||
|False|cv::filterHomographyDecompByVisibleRefpoints|vector_UMat,vector_UMat,UMat,UMat,UMat,UMat|input argument type is not supported: rotations vector_UMat|
|True|cv::filterSpeckles|Mat,double,int,double,Mat||
|False|cv::filterSpeckles|UMat,double,int,double,UMat|input argument type is not supported: img UMat|
|True|cv::find4QuadCornerSubpix|Mat,Mat,Size||
|False|cv::find4QuadCornerSubpix|UMat,UMat,Size|input argument type is not supported: img UMat|
|True|cv::findChessboardCorners|Mat,Size,Mat,int||
|False|cv::findChessboardCorners|UMat,Size,UMat,int|input argument type is not supported: image UMat|
|True|cv::findChessboardCornersSB|Mat,Size,Mat,int||
|False|cv::findChessboardCornersSB|UMat,Size,UMat,int|input argument type is not supported: image UMat|
|False|cv::findCirclesGrid|Mat,Size,Mat,int,Ptr<FeatureDetector>,CirclesGridFinderParameters|input argument type is not supported: blobDetector Ptr<FeatureDetector>|
|False|cv::findCirclesGrid|UMat,Size,UMat,int,Ptr<FeatureDetector>,CirclesGridFinderParameters|input argument type is not supported: image UMat|
|False|cv::findCirclesGrid|Mat,Size,Mat,int,Ptr<FeatureDetector>|input argument type is not supported: blobDetector Ptr<FeatureDetector>|
|False|cv::findCirclesGrid|UMat,Size,UMat,int,Ptr<FeatureDetector>|input argument type is not supported: image UMat|
|True|cv::findContours|Mat,vector_Mat,Mat,int,int,Point||
|False|cv::findContours|UMat,vector_UMat,UMat,int,int,Point|input argument type is not supported: image UMat|
|True|cv::findEssentialMat|Mat,Mat,Mat,int,double,double,Mat||
|False|cv::findEssentialMat|UMat,UMat,UMat,int,double,double,UMat|input argument type is not supported: points1 UMat|
|False|cv::findEssentialMat|Mat,Mat,double,Point2d,int,double,double,Mat|input argument type is not supported: pp Point2d|
|False|cv::findEssentialMat|UMat,UMat,double,Point2d,int,double,double,UMat|input argument type is not supported: points1 UMat|
|True|cv::findFundamentalMat|Mat,Mat,int,double,double,Mat||
|False|cv::findFundamentalMat|UMat,UMat,int,double,double,UMat|input argument type is not supported: points1 UMat|
|True|cv::findHomography|Mat,Mat,int,double,Mat,int,double||
|False|cv::findHomography|UMat,UMat,int,double,UMat,int,double|input argument type is not supported: srcPoints UMat|
|True|cv::findNonZero|Mat,Mat||
|False|cv::findNonZero|UMat,UMat|input argument type is not supported: src UMat|
|False|cv::findTransformECC|Mat,Mat,Mat,int,TermCriteria,Mat,int|input argument type is not supported: criteria TermCriteria|
|False|cv::findTransformECC|UMat,UMat,UMat,int,TermCriteria,UMat,int|input argument type is not supported: templateImage UMat|
|True|cv::fitEllipse|Mat||
|False|cv::fitEllipse|UMat|input argument type is not supported: points UMat|
|True|cv::fitEllipseAMS|Mat||
|False|cv::fitEllipseAMS|UMat|input argument type is not supported: points UMat|
|True|cv::fitEllipseDirect|Mat||
|False|cv::fitEllipseDirect|UMat|input argument type is not supported: points UMat|
|True|cv::fitLine|Mat,Mat,int,double,double,double||
|False|cv::fitLine|UMat,UMat,int,double,double,double|input argument type is not supported: points UMat|
|True|cv::flip|Mat,Mat,int||
|False|cv::flip|UMat,UMat,int|input argument type is not supported: src UMat|
|False|cv::floodFill|Mat,Mat,Point,Scalar,Rect*,Scalar,Scalar,int|input argument type is not supported: rect Rect*|
|False|cv::floodFill|UMat,UMat,Point,Scalar,Rect*,Scalar,Scalar,int|input argument type is not supported: image UMat|
|True|cv::gemm|Mat,Mat,double,Mat,double,Mat,int||
|False|cv::gemm|UMat,UMat,double,UMat,double,UMat,int|input argument type is not supported: src1 UMat|
|True|cv::getAffineTransform|Mat,Mat||
|False|cv::getAffineTransform|UMat,UMat|input argument type is not supported: src UMat|
|False|cv::getBuildInformation||retval type is not supported: String|
|False|cv::getCPUTickCount||retval type is not supported: int64|
|True|cv::getDefaultNewCameraMatrix|Mat,Size,bool||
|False|cv::getDefaultNewCameraMatrix|UMat,Size,bool|input argument type is not supported: cameraMatrix UMat|
|True|cv::getDerivKernels|Mat,Mat,int,int,int,bool,int||
|False|cv::getDerivKernels|UMat,UMat,int,int,int,bool,int|input argument type is not supported: kx UMat|
|True|cv::getFontScaleFromHeight|int,int,int||
|True|cv::getGaborKernel|Size,double,double,double,double,double,int||
|True|cv::getGaussianKernel|int,double,int||
|False|cv::getHardwareFeatureName|int|retval type is not supported: String|
|True|cv::getNumThreads|||
|True|cv::getNumberOfCPUs|||
|True|cv::getOptimalDFTSize|int||
|False|cv::getOptimalNewCameraMatrix|Mat,Mat,Size,double,Size,Rect*,bool|input argument type is not supported: validPixROI Rect*|
|False|cv::getOptimalNewCameraMatrix|UMat,UMat,Size,double,Size,Rect*,bool|input argument type is not supported: cameraMatrix UMat|
|True|cv::getPerspectiveTransform|Mat,Mat,int||
|False|cv::getPerspectiveTransform|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::getRectSubPix|Mat,Size,Point2f,Mat,int||
|False|cv::getRectSubPix|UMat,Size,Point2f,UMat,int|input argument type is not supported: image UMat|
|True|cv::getRotationMatrix2D|Point2f,double,double||
|True|cv::getStructuringElement|int,Size,Point||
|True|cv::getTextSize|String,int,double,int,int*||
|True|cv::getThreadNum|||
|False|cv::getTickCount||retval type is not supported: int64|
|True|cv::getTickFrequency|||
|True|cv::getTrackbarPos|String,String||
|False|cv::getValidDisparityROI|Rect,Rect,int,int,int|retval type is not supported: Rect|
|True|cv::getVersionMajor|||
|True|cv::getVersionMinor|||
|True|cv::getVersionRevision|||
|False|cv::getVersionString||retval type is not supported: String|
|False|cv::getWindowImageRect|String|retval type is not supported: Rect|
|True|cv::getWindowProperty|String,int||
|True|cv::goodFeaturesToTrack|Mat,Mat,int,double,double,Mat,int,bool,double||
|False|cv::goodFeaturesToTrack|UMat,UMat,int,double,double,UMat,int,bool,double|input argument type is not supported: image UMat|
|True|cv::goodFeaturesToTrack|Mat,Mat,int,double,double,Mat,int,int,bool,double||
|False|cv::goodFeaturesToTrack|UMat,UMat,int,double,double,UMat,int,int,bool,double|input argument type is not supported: image UMat|
|True|cv::grabCut|Mat,Mat,Rect,Mat,Mat,int,int||
|False|cv::grabCut|UMat,UMat,Rect,UMat,UMat,int,int|input argument type is not supported: img UMat|
|False|cv::groupRectangles|vector_Rect,vector_int,int,double|input argument type is not supported: rectList vector_Rect|
|True|cv::haveImageReader|String||
|True|cv::haveImageWriter|String||
|True|cv::haveOpenVX|||
|True|cv::hconcat|vector_Mat,Mat||
|False|cv::hconcat|vector_UMat,UMat|input argument type is not supported: src vector_UMat|
|True|cv::idct|Mat,Mat,int||
|False|cv::idct|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::idft|Mat,Mat,int,int||
|False|cv::idft|UMat,UMat,int,int|input argument type is not supported: src UMat|
|True|cv::illuminationChange|Mat,Mat,Mat,float,float||
|False|cv::illuminationChange|UMat,UMat,UMat,float,float|input argument type is not supported: src UMat|
|True|cv::imdecode|Mat,int||
|False|cv::imdecode|UMat,int|input argument type is not supported: buf UMat|
|False|cv::imencode|String,Mat,vector_uchar,vector_int|input argument type is not supported: buf vector_uchar|
|False|cv::imencode|String,UMat,vector_uchar,vector_int|input argument type is not supported: img UMat|
|True|cv::imread|String,int||
|True|cv::imreadmulti|String,vector_Mat,int||
|True|cv::imreadmulti|String,vector_Mat,int||
|True|cv::imshow|String,Mat||
|False|cv::imshow|String,cuda::GpuMat|input argument type is not supported: mat cuda::GpuMat|
|False|cv::imshow|String,UMat|input argument type is not supported: mat UMat|
|True|cv::imwrite|String,Mat,vector_int||
|False|cv::imwrite|String,UMat,vector_int|input argument type is not supported: img UMat|
|True|cv::inRange|Mat,Mat,Mat,Mat||
|False|cv::inRange|UMat,UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::initCameraMatrix2D|vector_Mat,vector_Mat,Size,double||
|False|cv::initCameraMatrix2D|vector_UMat,vector_UMat,Size,double|input argument type is not supported: objectPoints vector_UMat|
|True|cv::initUndistortRectifyMap|Mat,Mat,Mat,Mat,Size,int,Mat,Mat||
|False|cv::initUndistortRectifyMap|UMat,UMat,UMat,UMat,Size,int,UMat,UMat|input argument type is not supported: cameraMatrix UMat|
|True|cv::inpaint|Mat,Mat,Mat,double,int||
|False|cv::inpaint|UMat,UMat,UMat,double,int|input argument type is not supported: src UMat|
|True|cv::insertChannel|Mat,Mat,int||
|False|cv::insertChannel|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::integral|Mat,Mat,int||
|False|cv::integral|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::integral|Mat,Mat,Mat,int,int||
|False|cv::integral|UMat,UMat,UMat,int,int|input argument type is not supported: src UMat|
|True|cv::integral|Mat,Mat,Mat,Mat,int,int||
|False|cv::integral|UMat,UMat,UMat,UMat,int,int|input argument type is not supported: src UMat|
|True|cv::intersectConvexConvex|Mat,Mat,Mat,bool||
|False|cv::intersectConvexConvex|UMat,UMat,UMat,bool|input argument type is not supported: _p1 UMat|
|True|cv::invert|Mat,Mat,int||
|False|cv::invert|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::invertAffineTransform|Mat,Mat||
|False|cv::invertAffineTransform|UMat,UMat|input argument type is not supported: M UMat|
|True|cv::isContourConvex|Mat||
|False|cv::isContourConvex|UMat|input argument type is not supported: contour UMat|
|False|cv::kmeans|Mat,int,Mat,TermCriteria,int,int,Mat|input argument type is not supported: criteria TermCriteria|
|False|cv::kmeans|UMat,int,UMat,TermCriteria,int,int,UMat|input argument type is not supported: data UMat|
|True|cv::line|Mat,Point,Point,Scalar,int,int,int||
|False|cv::line|UMat,Point,Point,Scalar,int,int,int|input argument type is not supported: img UMat|
|True|cv::linearPolar|Mat,Mat,Point2f,double,int||
|False|cv::linearPolar|UMat,UMat,Point2f,double,int|input argument type is not supported: src UMat|
|True|cv::log|Mat,Mat||
|False|cv::log|UMat,UMat|input argument type is not supported: src UMat|
|True|cv::logPolar|Mat,Mat,Point2f,double,int||
|False|cv::logPolar|UMat,UMat,Point2f,double,int|input argument type is not supported: src UMat|
|True|cv::magnitude|Mat,Mat,Mat||
|False|cv::magnitude|UMat,UMat,UMat|input argument type is not supported: x UMat|
|True|cv::matMulDeriv|Mat,Mat,Mat,Mat||
|False|cv::matMulDeriv|UMat,UMat,UMat,UMat|input argument type is not supported: A UMat|
|True|cv::matchShapes|Mat,Mat,int,double||
|False|cv::matchShapes|UMat,UMat,int,double|input argument type is not supported: contour1 UMat|
|True|cv::matchTemplate|Mat,Mat,Mat,int,Mat||
|False|cv::matchTemplate|UMat,UMat,UMat,int,UMat|input argument type is not supported: image UMat|
|True|cv::max|Mat,Mat,Mat||
|False|cv::max|UMat,UMat,UMat|input argument type is not supported: src1 UMat|
|False|cv::mean|Mat,Mat|retval type is not supported: Scalar|
|False|cv::mean|UMat,UMat|retval type is not supported: Scalar|
|False|cv::meanShift|Mat,Rect,TermCriteria|output argument type is not supported: window Rect|
|False|cv::meanShift|UMat,Rect,TermCriteria|input argument type is not supported: probImage UMat|
|True|cv::meanStdDev|Mat,Mat,Mat,Mat||
|False|cv::meanStdDev|UMat,UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::medianBlur|Mat,Mat,int||
|False|cv::medianBlur|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::merge|vector_Mat,Mat||
|False|cv::merge|vector_UMat,UMat|input argument type is not supported: mv vector_UMat|
|True|cv::min|Mat,Mat,Mat||
|False|cv::min|UMat,UMat,UMat|input argument type is not supported: src1 UMat|
|True|cv::minAreaRect|Mat||
|False|cv::minAreaRect|UMat|input argument type is not supported: points UMat|
|True|cv::minEnclosingCircle|Mat,Point2f,float||
|False|cv::minEnclosingCircle|UMat,Point2f,float|input argument type is not supported: points UMat|
|True|cv::minEnclosingTriangle|Mat,Mat||
|False|cv::minEnclosingTriangle|UMat,UMat|input argument type is not supported: points UMat|
|False|cv::minMaxLoc|Mat,double*,double*,Point*,Point*,Mat|input argument type is not supported: minVal double*|
|False|cv::minMaxLoc|UMat,double*,double*,Point*,Point*,UMat|input argument type is not supported: src UMat|
|True|cv::mixChannels|vector_Mat,vector_Mat,vector_int||
|False|cv::mixChannels|vector_UMat,vector_UMat,vector_int|input argument type is not supported: src vector_UMat|
|False|cv::moments|Mat,bool|retval type is not supported: Moments|
|False|cv::moments|UMat,bool|retval type is not supported: Moments|
|True|cv::morphologyEx|Mat,Mat,int,Mat,Point,int,int,Scalar||
|False|cv::morphologyEx|UMat,UMat,int,UMat,Point,int,int,Scalar|input argument type is not supported: src UMat|
|True|cv::moveWindow|String,int,int||
|True|cv::mulSpectrums|Mat,Mat,Mat,int,bool||
|False|cv::mulSpectrums|UMat,UMat,UMat,int,bool|input argument type is not supported: a UMat|
|True|cv::mulTransposed|Mat,Mat,bool,Mat,double,int||
|False|cv::mulTransposed|UMat,UMat,bool,UMat,double,int|input argument type is not supported: src UMat|
|True|cv::multiply|Mat,Mat,Mat,double,int||
|False|cv::multiply|UMat,UMat,UMat,double,int|input argument type is not supported: src1 UMat|
|True|cv::namedWindow|String,int||
|True|cv::norm|Mat,int,Mat||
|False|cv::norm|UMat,int,UMat|input argument type is not supported: src1 UMat|
|True|cv::norm|Mat,Mat,int,Mat||
|False|cv::norm|UMat,UMat,int,UMat|input argument type is not supported: src1 UMat|
|True|cv::normalize|Mat,Mat,double,double,int,int,Mat||
|False|cv::normalize|UMat,UMat,double,double,int,int,UMat|input argument type is not supported: src UMat|
|True|cv::patchNaNs|Mat,double||
|False|cv::patchNaNs|UMat,double|input argument type is not supported: a UMat|
|True|cv::pencilSketch|Mat,Mat,Mat,float,float,float||
|False|cv::pencilSketch|UMat,UMat,UMat,float,float,float|input argument type is not supported: src UMat|
|True|cv::perspectiveTransform|Mat,Mat,Mat||
|False|cv::perspectiveTransform|UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::phase|Mat,Mat,Mat,bool||
|False|cv::phase|UMat,UMat,UMat,bool|input argument type is not supported: x UMat|
|False|cv::phaseCorrelate|Mat,Mat,Mat,double*|retval type is not supported: Point2d|
|False|cv::phaseCorrelate|UMat,UMat,UMat,double*|retval type is not supported: Point2d|
|True|cv::pointPolygonTest|Mat,Point2f,bool||
|False|cv::pointPolygonTest|UMat,Point2f,bool|input argument type is not supported: contour UMat|
|True|cv::polarToCart|Mat,Mat,Mat,Mat,bool||
|False|cv::polarToCart|UMat,UMat,UMat,UMat,bool|input argument type is not supported: magnitude UMat|
|True|cv::polylines|Mat,vector_Mat,bool,Scalar,int,int,int||
|False|cv::polylines|UMat,vector_UMat,bool,Scalar,int,int,int|input argument type is not supported: img UMat|
|True|cv::pow|Mat,double,Mat||
|False|cv::pow|UMat,double,UMat|input argument type is not supported: src UMat|
|True|cv::preCornerDetect|Mat,Mat,int,int||
|False|cv::preCornerDetect|UMat,UMat,int,int|input argument type is not supported: src UMat|
|True|cv::projectPoints|Mat,Mat,Mat,Mat,Mat,Mat,Mat,double||
|False|cv::projectPoints|UMat,UMat,UMat,UMat,UMat,UMat,UMat,double|input argument type is not supported: objectPoints UMat|
|True|cv::putText|Mat,String,Point,int,double,Scalar,int,int,bool||
|False|cv::putText|UMat,String,Point,int,double,Scalar,int,int,bool|input argument type is not supported: img UMat|
|True|cv::pyrDown|Mat,Mat,Size,int||
|False|cv::pyrDown|UMat,UMat,Size,int|input argument type is not supported: src UMat|
|False|cv::pyrMeanShiftFiltering|Mat,Mat,double,double,int,TermCriteria|input argument type is not supported: termcrit TermCriteria|
|False|cv::pyrMeanShiftFiltering|UMat,UMat,double,double,int,TermCriteria|input argument type is not supported: src UMat|
|True|cv::pyrUp|Mat,Mat,Size,int||
|False|cv::pyrUp|UMat,UMat,Size,int|input argument type is not supported: src UMat|
|True|cv::randShuffle|Mat,double,RNG*||
|False|cv::randShuffle|UMat,double,RNG*|input argument type is not supported: dst UMat|
|True|cv::randn|Mat,Mat,Mat||
|False|cv::randn|UMat,UMat,UMat|input argument type is not supported: dst UMat|
|True|cv::randu|Mat,Mat,Mat||
|False|cv::randu|UMat,UMat,UMat|input argument type is not supported: dst UMat|
|True|cv::readOpticalFlow|String||
|True|cv::recoverPose|Mat,Mat,Mat,Mat,Mat,Mat,Mat||
|False|cv::recoverPose|UMat,UMat,UMat,UMat,UMat,UMat,UMat|input argument type is not supported: E UMat|
|False|cv::recoverPose|Mat,Mat,Mat,Mat,Mat,double,Point2d,Mat|input argument type is not supported: pp Point2d|
|False|cv::recoverPose|UMat,UMat,UMat,UMat,UMat,double,Point2d,UMat|input argument type is not supported: E UMat|
|True|cv::recoverPose|Mat,Mat,Mat,Mat,Mat,Mat,double,Mat,Mat||
|False|cv::recoverPose|UMat,UMat,UMat,UMat,UMat,UMat,double,UMat,UMat|input argument type is not supported: E UMat|
|True|cv::rectangle|Mat,Point,Point,Scalar,int,int,int||
|False|cv::rectangle|UMat,Point,Point,Scalar,int,int,int|input argument type is not supported: img UMat|
|True|cv::rectangle|Mat,Rect,Scalar,int,int,int||
|False|cv::rectangle|UMat,Rect,Scalar,int,int,int|input argument type is not supported: img UMat|
|False|cv::rectify3Collinear|Mat,Mat,Mat,Mat,Mat,Mat,vector_Mat,vector_Mat,Size,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,double,Size,Rect*,Rect*,int|input argument type is not supported: roi1 Rect*|
|False|cv::rectify3Collinear|UMat,UMat,UMat,UMat,UMat,UMat,vector_UMat,vector_UMat,Size,UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,double,Size,Rect*,Rect*,int|input argument type is not supported: cameraMatrix1 UMat|
|True|cv::reduce|Mat,Mat,int,int,int||
|False|cv::reduce|UMat,UMat,int,int,int|input argument type is not supported: src UMat|
|True|cv::remap|Mat,Mat,Mat,Mat,int,int,Scalar||
|False|cv::remap|UMat,UMat,UMat,UMat,int,int,Scalar|input argument type is not supported: src UMat|
|True|cv::repeat|Mat,int,int,Mat||
|False|cv::repeat|UMat,int,int,UMat|input argument type is not supported: src UMat|
|True|cv::reprojectImageTo3D|Mat,Mat,Mat,bool,int||
|False|cv::reprojectImageTo3D|UMat,UMat,UMat,bool,int|input argument type is not supported: disparity UMat|
|True|cv::resize|Mat,Mat,Size,double,double,int||
|False|cv::resize|UMat,UMat,Size,double,double,int|input argument type is not supported: src UMat|
|True|cv::resizeWindow|String,int,int||
|True|cv::resizeWindow|String,Size||
|True|cv::rotate|Mat,Mat,int||
|False|cv::rotate|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::rotatedRectangleIntersection|RotatedRect,RotatedRect,Mat||
|False|cv::rotatedRectangleIntersection|RotatedRect,RotatedRect,UMat|input argument type is not supported: intersectingRegion UMat|
|True|cv::sampsonDistance|Mat,Mat,Mat||
|False|cv::sampsonDistance|UMat,UMat,UMat|input argument type is not supported: pt1 UMat|
|True|cv::scaleAdd|Mat,double,Mat,Mat||
|False|cv::scaleAdd|UMat,double,UMat,UMat|input argument type is not supported: src1 UMat|
|True|cv::seamlessClone|Mat,Mat,Mat,Point,Mat,int||
|False|cv::seamlessClone|UMat,UMat,UMat,Point,UMat,int|input argument type is not supported: src UMat|
|False|cv::selectROI|String,Mat,bool,bool|retval type is not supported: Rect|
|False|cv::selectROI|String,UMat,bool,bool|retval type is not supported: Rect|
|False|cv::selectROI|Mat,bool,bool|retval type is not supported: Rect|
|False|cv::selectROI|UMat,bool,bool|retval type is not supported: Rect|
|False|cv::selectROIs|String,Mat,vector_Rect,bool,bool|input argument type is not supported: boundingBoxes vector_Rect|
|False|cv::selectROIs|String,UMat,vector_Rect,bool,bool|input argument type is not supported: img UMat|
|True|cv::sepFilter2D|Mat,Mat,int,Mat,Mat,Point,double,int||
|False|cv::sepFilter2D|UMat,UMat,int,UMat,UMat,Point,double,int|input argument type is not supported: src UMat|
|True|cv::setIdentity|Mat,Scalar||
|False|cv::setIdentity|UMat,Scalar|input argument type is not supported: mtx UMat|
|True|cv::setNumThreads|int||
|True|cv::setRNGSeed|int||
|True|cv::setTrackbarMax|String,String,int||
|True|cv::setTrackbarMin|String,String,int||
|True|cv::setTrackbarPos|String,String,int||
|True|cv::setUseOpenVX|bool||
|True|cv::setUseOptimized|bool||
|True|cv::setWindowProperty|String,int,double||
|True|cv::setWindowTitle|String,String||
|True|cv::solve|Mat,Mat,Mat,int||
|False|cv::solve|UMat,UMat,UMat,int|input argument type is not supported: src1 UMat|
|True|cv::solveCubic|Mat,Mat||
|False|cv::solveCubic|UMat,UMat|input argument type is not supported: coeffs UMat|
|True|cv::solveLP|Mat,Mat,Mat||
|False|cv::solveLP|UMat,UMat,UMat|input argument type is not supported: Func UMat|
|True|cv::solveP3P|Mat,Mat,Mat,Mat,vector_Mat,vector_Mat,int||
|False|cv::solveP3P|UMat,UMat,UMat,UMat,vector_UMat,vector_UMat,int|input argument type is not supported: objectPoints UMat|
|True|cv::solvePnP|Mat,Mat,Mat,Mat,Mat,Mat,bool,int||
|False|cv::solvePnP|UMat,UMat,UMat,UMat,UMat,UMat,bool,int|input argument type is not supported: objectPoints UMat|
|False|cv::solvePnPGeneric|Mat,Mat,Mat,Mat,vector_Mat,vector_Mat,bool,SolvePnPMethod,Mat,Mat,Mat|input argument type is not supported: flags SolvePnPMethod|
|False|cv::solvePnPGeneric|UMat,UMat,UMat,UMat,vector_UMat,vector_UMat,bool,SolvePnPMethod,UMat,UMat,UMat|input argument type is not supported: objectPoints UMat|
|True|cv::solvePnPRansac|Mat,Mat,Mat,Mat,Mat,Mat,bool,int,float,double,Mat,int||
|False|cv::solvePnPRansac|UMat,UMat,UMat,UMat,UMat,UMat,bool,int,float,double,UMat,int|input argument type is not supported: objectPoints UMat|
|False|cv::solvePnPRefineLM|Mat,Mat,Mat,Mat,Mat,Mat,TermCriteria|input argument type is not supported: criteria TermCriteria|
|False|cv::solvePnPRefineLM|UMat,UMat,UMat,UMat,UMat,UMat,TermCriteria|input argument type is not supported: objectPoints UMat|
|False|cv::solvePnPRefineVVS|Mat,Mat,Mat,Mat,Mat,Mat,TermCriteria,double|input argument type is not supported: criteria TermCriteria|
|False|cv::solvePnPRefineVVS|UMat,UMat,UMat,UMat,UMat,UMat,TermCriteria,double|input argument type is not supported: objectPoints UMat|
|True|cv::solvePoly|Mat,Mat,int||
|False|cv::solvePoly|UMat,UMat,int|input argument type is not supported: coeffs UMat|
|True|cv::sort|Mat,Mat,int||
|False|cv::sort|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::sortIdx|Mat,Mat,int||
|False|cv::sortIdx|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::spatialGradient|Mat,Mat,Mat,int,int||
|False|cv::spatialGradient|UMat,UMat,UMat,int,int|input argument type is not supported: src UMat|
|True|cv::split|Mat,vector_Mat||
|False|cv::split|UMat,vector_UMat|input argument type is not supported: m UMat|
|True|cv::sqrBoxFilter|Mat,Mat,int,Size,Point,bool,int||
|False|cv::sqrBoxFilter|UMat,UMat,int,Size,Point,bool,int|input argument type is not supported: src UMat|
|True|cv::sqrt|Mat,Mat||
|False|cv::sqrt|UMat,UMat|input argument type is not supported: src UMat|
|True|cv::startWindowThread|||
|False|cv::stereoCalibrate|vector_Mat,vector_Mat,vector_Mat,Mat,Mat,Mat,Mat,Size,Mat,Mat,Mat,Mat,int,TermCriteria|input argument type is not supported: criteria TermCriteria|
|False|cv::stereoCalibrate|vector_UMat,vector_UMat,vector_UMat,UMat,UMat,UMat,UMat,Size,UMat,UMat,UMat,UMat,int,TermCriteria|input argument type is not supported: objectPoints vector_UMat|
|False|cv::stereoCalibrate|vector_Mat,vector_Mat,vector_Mat,Mat,Mat,Mat,Mat,Size,Mat,Mat,Mat,Mat,Mat,int,TermCriteria|input argument type is not supported: criteria TermCriteria|
|False|cv::stereoCalibrate|vector_UMat,vector_UMat,vector_UMat,UMat,UMat,UMat,UMat,Size,UMat,UMat,UMat,UMat,UMat,int,TermCriteria|input argument type is not supported: objectPoints vector_UMat|
|False|cv::stereoRectify|Mat,Mat,Mat,Mat,Size,Mat,Mat,Mat,Mat,Mat,Mat,Mat,int,double,Size,Rect*,Rect*|input argument type is not supported: validPixROI1 Rect*|
|False|cv::stereoRectify|UMat,UMat,UMat,UMat,Size,UMat,UMat,UMat,UMat,UMat,UMat,UMat,int,double,Size,Rect*,Rect*|input argument type is not supported: cameraMatrix1 UMat|
|True|cv::stereoRectifyUncalibrated|Mat,Mat,Mat,Size,Mat,Mat,double||
|False|cv::stereoRectifyUncalibrated|UMat,UMat,UMat,Size,UMat,UMat,double|input argument type is not supported: points1 UMat|
|True|cv::stylization|Mat,Mat,float,float||
|False|cv::stylization|UMat,UMat,float,float|input argument type is not supported: src UMat|
|True|cv::subtract|Mat,Mat,Mat,Mat,int||
|False|cv::subtract|UMat,UMat,UMat,UMat,int|input argument type is not supported: src1 UMat|
|False|cv::sum|Mat|retval type is not supported: Scalar|
|False|cv::sum|UMat|retval type is not supported: Scalar|
|True|cv::textureFlattening|Mat,Mat,Mat,float,float,int||
|False|cv::textureFlattening|UMat,UMat,UMat,float,float,int|input argument type is not supported: src UMat|
|True|cv::threshold|Mat,Mat,double,double,int||
|False|cv::threshold|UMat,UMat,double,double,int|input argument type is not supported: src UMat|
|False|cv::trace|Mat|retval type is not supported: Scalar|
|False|cv::trace|UMat|retval type is not supported: Scalar|
|True|cv::transform|Mat,Mat,Mat||
|False|cv::transform|UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::transpose|Mat,Mat||
|False|cv::transpose|UMat,UMat|input argument type is not supported: src UMat|
|True|cv::triangulatePoints|Mat,Mat,Mat,Mat,Mat||
|False|cv::triangulatePoints|UMat,UMat,UMat,UMat,UMat|input argument type is not supported: projMatr1 UMat|
|True|cv::undistort|Mat,Mat,Mat,Mat,Mat||
|False|cv::undistort|UMat,UMat,UMat,UMat,UMat|input argument type is not supported: src UMat|
|True|cv::undistortPoints|Mat,Mat,Mat,Mat,Mat,Mat||
|False|cv::undistortPoints|UMat,UMat,UMat,UMat,UMat,UMat|input argument type is not supported: src UMat|
|False|cv::undistortPoints|Mat,Mat,Mat,Mat,Mat,Mat,TermCriteria|input argument type is not supported: criteria TermCriteria|
|False|cv::undistortPoints|UMat,UMat,UMat,UMat,UMat,UMat,TermCriteria|input argument type is not supported: src UMat|
|True|cv::useOpenVX|||
|True|cv::useOptimized|||
|True|cv::validateDisparity|Mat,Mat,int,int,int||
|False|cv::validateDisparity|UMat,UMat,int,int,int|input argument type is not supported: disparity UMat|
|True|cv::vconcat|vector_Mat,Mat||
|False|cv::vconcat|vector_UMat,UMat|input argument type is not supported: src vector_UMat|
|True|cv::waitKey|int||
|True|cv::waitKeyEx|int||
|True|cv::warpAffine|Mat,Mat,Mat,Size,int,int,Scalar||
|False|cv::warpAffine|UMat,UMat,UMat,Size,int,int,Scalar|input argument type is not supported: src UMat|
|True|cv::warpPerspective|Mat,Mat,Mat,Size,int,int,Scalar||
|False|cv::warpPerspective|UMat,UMat,UMat,Size,int,int,Scalar|input argument type is not supported: src UMat|
|True|cv::warpPolar|Mat,Mat,Size,Point2f,double,int||
|False|cv::warpPolar|UMat,UMat,Size,Point2f,double,int|input argument type is not supported: src UMat|
|True|cv::watershed|Mat,Mat||
|False|cv::watershed|UMat,UMat|input argument type is not supported: image UMat|
|True|cv::writeOpticalFlow|String,Mat||
|False|cv::writeOpticalFlow|String,UMat|input argument type is not supported: flow UMat|
|False|cv::aruco::Board::create|vector_Mat,Ptr<Dictionary>,Mat|retval type is not supported: Ptr<Board>|
|False|cv::aruco::Board::create|vector_UMat,Ptr<Dictionary>,UMat|retval type is not supported: Ptr<Board>|
|False|cv::aruco::CharucoBoard::create|int,int,float,float,Ptr<Dictionary>|retval type is not supported: Ptr<CharucoBoard>|
|False|cv::aruco::DetectorParameters::create||retval type is not supported: Ptr<DetectorParameters>|
|False|cv::aruco::Dictionary::create|int,int,int|retval type is not supported: Ptr<Dictionary>|
|False|cv::aruco::Dictionary::create|int,int,Ptr<Dictionary>,int|retval type is not supported: Ptr<Dictionary>|
|False|cv::aruco::Dictionary::get|int|retval type is not supported: Ptr<Dictionary>|
|True|cv::aruco::Dictionary::getBitsFromByteList|Mat,int||
|True|cv::aruco::Dictionary::getBitsFromByteList|Mat,int||
|True|cv::aruco::Dictionary::getByteListFromBits|Mat||
|True|cv::aruco::Dictionary::getByteListFromBits|Mat||
|False|cv::aruco::GridBoard::create|int,int,float,float,Ptr<Dictionary>,int|retval type is not supported: Ptr<GridBoard>|
|False|cv::aruco::calibrateCameraAruco|vector_Mat,Mat,Mat,Ptr<Board>,Size,Mat,Mat,vector_Mat,vector_Mat,int,TermCriteria|input argument type is not supported: board Ptr<Board>|
|False|cv::aruco::calibrateCameraAruco|vector_UMat,UMat,UMat,Ptr<Board>,Size,UMat,UMat,vector_UMat,vector_UMat,int,TermCriteria|input argument type is not supported: corners vector_UMat|
|False|cv::aruco::calibrateCameraAruco|vector_Mat,Mat,Mat,Ptr<Board>,Size,Mat,Mat,vector_Mat,vector_Mat,Mat,Mat,Mat,int,TermCriteria|input argument type is not supported: board Ptr<Board>|
|False|cv::aruco::calibrateCameraAruco|vector_UMat,UMat,UMat,Ptr<Board>,Size,UMat,UMat,vector_UMat,vector_UMat,UMat,UMat,UMat,int,TermCriteria|input argument type is not supported: corners vector_UMat|
|False|cv::aruco::calibrateCameraCharuco|vector_Mat,vector_Mat,Ptr<CharucoBoard>,Size,Mat,Mat,vector_Mat,vector_Mat,int,TermCriteria|input argument type is not supported: board Ptr<CharucoBoard>|
|False|cv::aruco::calibrateCameraCharuco|vector_UMat,vector_UMat,Ptr<CharucoBoard>,Size,UMat,UMat,vector_UMat,vector_UMat,int,TermCriteria|input argument type is not supported: charucoCorners vector_UMat|
|False|cv::aruco::calibrateCameraCharuco|vector_Mat,vector_Mat,Ptr<CharucoBoard>,Size,Mat,Mat,vector_Mat,vector_Mat,Mat,Mat,Mat,int,TermCriteria|input argument type is not supported: board Ptr<CharucoBoard>|
|False|cv::aruco::calibrateCameraCharuco|vector_UMat,vector_UMat,Ptr<CharucoBoard>,Size,UMat,UMat,vector_UMat,vector_UMat,UMat,UMat,UMat,int,TermCriteria|input argument type is not supported: charucoCorners vector_UMat|
|False|cv::aruco::generateCustomDictionary|int,int,int|retval type is not supported: Ptr<Dictionary>|
|False|cv::aruco::generateCustomDictionary|int,int,Ptr<Dictionary>,int|retval type is not supported: Ptr<Dictionary>|
|True|cv::aruco::detectCharucoDiamond|Mat,vector_Mat,Mat,float,vector_Mat,Mat,Mat,Mat||
|False|cv::aruco::detectCharucoDiamond|UMat,vector_UMat,UMat,float,vector_UMat,UMat,UMat,UMat|input argument type is not supported: image UMat|
|False|cv::aruco::detectMarkers|Mat,Ptr<Dictionary>,vector_Mat,Mat,Ptr<DetectorParameters>,vector_Mat,Mat,Mat|input argument type is not supported: dictionary Ptr<Dictionary>|
|False|cv::aruco::detectMarkers|UMat,Ptr<Dictionary>,vector_UMat,UMat,Ptr<DetectorParameters>,vector_UMat,UMat,UMat|input argument type is not supported: image UMat|
|True|cv::aruco::drawAxis|Mat,Mat,Mat,Mat,Mat,float||
|False|cv::aruco::drawAxis|UMat,UMat,UMat,UMat,UMat,float|input argument type is not supported: image UMat|
|True|cv::aruco::drawDetectedCornersCharuco|Mat,Mat,Mat,Scalar||
|False|cv::aruco::drawDetectedCornersCharuco|UMat,UMat,UMat,Scalar|input argument type is not supported: image UMat|
|True|cv::aruco::drawDetectedDiamonds|Mat,vector_Mat,Mat,Scalar||
|False|cv::aruco::drawDetectedDiamonds|UMat,vector_UMat,UMat,Scalar|input argument type is not supported: image UMat|
|True|cv::aruco::drawDetectedMarkers|Mat,vector_Mat,Mat,Scalar||
|False|cv::aruco::drawDetectedMarkers|UMat,vector_UMat,UMat,Scalar|input argument type is not supported: image UMat|
|False|cv::aruco::drawMarker|Ptr<Dictionary>,int,int,Mat,int|input argument type is not supported: dictionary Ptr<Dictionary>|
|False|cv::aruco::drawMarker|Ptr<Dictionary>,int,int,UMat,int|input argument type is not supported: dictionary Ptr<Dictionary>|
|False|cv::aruco::drawPlanarBoard|Ptr<Board>,Size,Mat,int,int|input argument type is not supported: board Ptr<Board>|
|False|cv::aruco::drawPlanarBoard|Ptr<Board>,Size,UMat,int,int|input argument type is not supported: board Ptr<Board>|
|False|cv::aruco::estimatePoseBoard|vector_Mat,Mat,Ptr<Board>,Mat,Mat,Mat,Mat,bool|input argument type is not supported: board Ptr<Board>|
|False|cv::aruco::estimatePoseBoard|vector_UMat,UMat,Ptr<Board>,UMat,UMat,UMat,UMat,bool|input argument type is not supported: corners vector_UMat|
|False|cv::aruco::estimatePoseCharucoBoard|Mat,Mat,Ptr<CharucoBoard>,Mat,Mat,Mat,Mat,bool|input argument type is not supported: board Ptr<CharucoBoard>|
|False|cv::aruco::estimatePoseCharucoBoard|UMat,UMat,Ptr<CharucoBoard>,UMat,UMat,UMat,UMat,bool|input argument type is not supported: charucoCorners UMat|
|True|cv::aruco::estimatePoseSingleMarkers|vector_Mat,float,Mat,Mat,Mat,Mat,Mat||
|False|cv::aruco::estimatePoseSingleMarkers|vector_UMat,float,UMat,UMat,UMat,UMat,UMat|input argument type is not supported: corners vector_UMat|
|False|cv::aruco::getBoardObjectAndImagePoints|Ptr<Board>,vector_Mat,Mat,Mat,Mat|input argument type is not supported: board Ptr<Board>|
|False|cv::aruco::getBoardObjectAndImagePoints|Ptr<Board>,vector_UMat,UMat,UMat,UMat|input argument type is not supported: board Ptr<Board>|
|False|cv::aruco::getPredefinedDictionary|int|retval type is not supported: Ptr<Dictionary>|
|False|cv::aruco::interpolateCornersCharuco|vector_Mat,Mat,Mat,Ptr<CharucoBoard>,Mat,Mat,Mat,Mat,int|input argument type is not supported: board Ptr<CharucoBoard>|
|False|cv::aruco::interpolateCornersCharuco|vector_UMat,UMat,UMat,Ptr<CharucoBoard>,UMat,UMat,UMat,UMat,int|input argument type is not supported: markerCorners vector_UMat|
|False|cv::aruco::refineDetectedMarkers|Mat,Ptr<Board>,vector_Mat,Mat,vector_Mat,Mat,Mat,float,float,bool,Mat,Ptr<DetectorParameters>|input argument type is not supported: board Ptr<Board>|
|False|cv::aruco::refineDetectedMarkers|UMat,Ptr<Board>,vector_UMat,UMat,vector_UMat,UMat,UMat,float,float,bool,UMat,Ptr<DetectorParameters>|input argument type is not supported: image UMat|
|False|cv::bgsegm::createBackgroundSubtractorCNT|int,bool,int,bool|retval type is not supported: Ptr<BackgroundSubtractorCNT>|
|False|cv::bgsegm::createBackgroundSubtractorGMG|int,double|retval type is not supported: Ptr<BackgroundSubtractorGMG>|
|False|cv::bgsegm::createBackgroundSubtractorGSOC|int,int,float,float,int,float,float,float,float,float,float|retval type is not supported: Ptr<BackgroundSubtractorGSOC>|
|False|cv::bgsegm::createBackgroundSubtractorLSBP|int,int,int,float,float,float,float,float,float,float,float,int,int|retval type is not supported: Ptr<BackgroundSubtractorLSBP>|
|False|cv::bgsegm::createBackgroundSubtractorMOG|int,int,double,double|retval type is not supported: Ptr<BackgroundSubtractorMOG>|
|False|cv::bgsegm::createSyntheticSequenceGenerator|Mat,Mat,double,double,double,double|retval type is not supported: Ptr<SyntheticSequenceGenerator>|
|False|cv::bgsegm::createSyntheticSequenceGenerator|UMat,UMat,double,double,double,double|retval type is not supported: Ptr<SyntheticSequenceGenerator>|
|False|cv::bioinspired::RetinaFastToneMapping::create|Size|retval type is not supported: Ptr<RetinaFastToneMapping>|
|False|cv::bioinspired::Retina::create|Size|retval type is not supported: Ptr<Retina>|
|False|cv::bioinspired::Retina::create|Size,bool,int,bool,float,float|retval type is not supported: Ptr<Retina>|
|False|cv::bioinspired::TransientAreasSegmentationModule::create|Size|retval type is not supported: Ptr<TransientAreasSegmentationModule>|
|False|cv::cuda::Event::elapsedTime|Event,Event|input argument type is not supported: start Event|
|False|cv::cuda::GpuMat::defaultAllocator||retval type is not supported: GpuMat::Allocator*|
|False|cv::cuda::GpuMat::setDefaultAllocator|GpuMat_Allocator*|input argument type is not supported: allocator GpuMat_Allocator*|
|False|cv::cuda::Stream::Null||retval type is not supported: Stream|
|True|cv::cuda::TargetArchs::has|int,int||
|True|cv::cuda::TargetArchs::hasBin|int,int||
|True|cv::cuda::TargetArchs::hasEqualOrGreater|int,int||
|True|cv::cuda::TargetArchs::hasEqualOrGreaterBin|int,int||
|True|cv::cuda::TargetArchs::hasEqualOrGreaterPtx|int,int||
|True|cv::cuda::TargetArchs::hasEqualOrLessPtx|int,int||
|True|cv::cuda::TargetArchs::hasPtx|int,int||
|True|cv::cuda::createContinuous|int,int,int,Mat||
|False|cv::cuda::createContinuous|int,int,int,cuda::GpuMat|input argument type is not supported: arr cuda::GpuMat|
|False|cv::cuda::createContinuous|int,int,int,UMat|input argument type is not supported: arr UMat|
|True|cv::cuda::ensureSizeIsEnough|int,int,int,Mat||
|False|cv::cuda::ensureSizeIsEnough|int,int,int,cuda::GpuMat|input argument type is not supported: arr cuda::GpuMat|
|False|cv::cuda::ensureSizeIsEnough|int,int,int,UMat|input argument type is not supported: arr UMat|
|True|cv::cuda::getCudaEnabledDeviceCount|||
|True|cv::cuda::getDevice|||
|True|cv::cuda::printCudaDeviceInfo|int||
|True|cv::cuda::printShortCudaDeviceInfo|int||
|True|cv::cuda::registerPageLocked|Mat||
|True|cv::cuda::registerPageLocked|Mat||
|True|cv::cuda::registerPageLocked|Mat||
|True|cv::cuda::resetDevice|||
|True|cv::cuda::setBufferPoolConfig|int,size_t,int||
|True|cv::cuda::setBufferPoolUsage|bool||
|True|cv::cuda::setDevice|int||
|True|cv::cuda::unregisterPageLocked|Mat||
|True|cv::cuda::unregisterPageLocked|Mat||
|True|cv::cuda::unregisterPageLocked|Mat||
|False|cv::detail::BestOf2NearestMatcher::create|bool,float,int,int|retval type is not supported: Ptr<BestOf2NearestMatcher>|
|False|cv::detail::Blender::createDefault|int,bool|retval type is not supported: Ptr<Blender>|
|False|cv::detail::ExposureCompensator::createDefault|int|retval type is not supported: Ptr<ExposureCompensator>|
|False|cv::detail::SeamFinder::createDefault|int|retval type is not supported: Ptr<SeamFinder>|
|False|cv::detail::Timelapser::createDefault|int|retval type is not supported: Ptr<Timelapser>|
|True|cv::detail::calibrateRotatingCamera|vector_Mat,Mat||
|True|cv::detail::calibrateRotatingCamera|vector_Mat,Mat||
|False|cv::detail::computeImageFeatures|Ptr<Feature2D>,vector_Mat,vector_ImageFeatures,vector_Mat|input argument type is not supported: featuresFinder Ptr<Feature2D>|
|False|cv::detail::computeImageFeatures|Ptr<Feature2D>,vector_UMat,vector_ImageFeatures,vector_UMat|input argument type is not supported: featuresFinder Ptr<Feature2D>|
|False|cv::detail::computeImageFeatures|Ptr<Feature2D>,Mat,ImageFeatures,Mat|input argument type is not supported: featuresFinder Ptr<Feature2D>|
|False|cv::detail::computeImageFeatures|Ptr<Feature2D>,UMat,ImageFeatures,UMat|input argument type is not supported: featuresFinder Ptr<Feature2D>|
|False|cv::detail::createLaplacePyr|Mat,int,vector_UMat|input argument type is not supported: pyr vector_UMat|
|False|cv::detail::createLaplacePyr|UMat,int,vector_UMat|input argument type is not supported: img UMat|
|False|cv::detail::createLaplacePyrGpu|Mat,int,vector_UMat|input argument type is not supported: pyr vector_UMat|
|False|cv::detail::createLaplacePyrGpu|UMat,int,vector_UMat|input argument type is not supported: img UMat|
|True|cv::detail::createWeightMap|Mat,float,Mat||
|False|cv::detail::createWeightMap|UMat,float,UMat|input argument type is not supported: mask UMat|
|True|cv::detail::focalsFromHomography|Mat,double,double,bool,bool||
|True|cv::detail::focalsFromHomography|Mat,double,double,bool,bool||
|False|cv::detail::leaveBiggestComponent|vector_ImageFeatures,vector_MatchesInfo,float|retval type is not supported: std::vector<int>|
|False|cv::detail::matchesGraphAsString|vector_String,vector_MatchesInfo,float|retval type is not supported: String|
|True|cv::detail::normalizeUsingWeightMap|Mat,Mat||
|False|cv::detail::normalizeUsingWeightMap|UMat,UMat|input argument type is not supported: weight UMat|
|True|cv::detail::overlapRoi|Point,Point,Size,Size,Rect||
|False|cv::detail::restoreImageFromLaplacePyr|vector_UMat|input argument type is not supported: pyr vector_UMat|
|False|cv::detail::restoreImageFromLaplacePyrGpu|vector_UMat|input argument type is not supported: pyr vector_UMat|
|False|cv::detail::resultRoi|vector_Point,vector_UMat|retval type is not supported: Rect|
|False|cv::detail::resultRoi|vector_Point,vector_Size|retval type is not supported: Rect|
|False|cv::detail::resultRoiIntersection|vector_Point,vector_Size|retval type is not supported: Rect|
|True|cv::detail::resultTl|vector_Point||
|True|cv::detail::selectRandomSubset|int,int,vector_int||
|True|cv::detail::stitchingLogLevel|||
|False|cv::detail::waveCorrect|vector_Mat,WaveCorrectKind|input argument type is not supported: kind WaveCorrectKind|
|False|cv::detail::waveCorrect|vector_Mat,WaveCorrectKind|input argument type is not supported: kind WaveCorrectKind|
|False|cv::dnn::NMSBoxes|vector_Rect,vector_float,float,float,vector_int,float,int|input argument type is not supported: bboxes vector_Rect|
|False|cv::dnn::NMSBoxes|vector_Rect2d,vector_float,float,float,vector_int,float,int|input argument type is not supported: bboxes vector_Rect2d|
|False|cv::dnn::NMSBoxes|vector_RotatedRect,vector_float,float,float,vector_int,float,int|input argument type is not supported: bboxes vector_RotatedRect|
|False|cv::dnn::Net::readFromModelOptimizer|String,String|retval type is not supported: Net|
|False|cv::dnn::Net::readFromModelOptimizer|vector_uchar,vector_uchar|retval type is not supported: Net|
|True|cv::dnn::blobFromImage|Mat,double,Size,Scalar,bool,bool,int||
|False|cv::dnn::blobFromImage|UMat,double,Size,Scalar,bool,bool,int|input argument type is not supported: image UMat|
|True|cv::dnn::blobFromImages|vector_Mat,double,Size,Scalar,bool,bool,int||
|False|cv::dnn::blobFromImages|vector_UMat,double,Size,Scalar,bool,bool,int|input argument type is not supported: images vector_UMat|
|True|cv::dnn::imagesFromBlob|Mat,vector_Mat||
|False|cv::dnn::imagesFromBlob|Mat,vector_UMat|input argument type is not supported: images_ vector_UMat|
|False|cv::dnn::readNet|String,String,String|retval type is not supported: Net|
|False|cv::dnn::readNet|String,vector_uchar,vector_uchar|retval type is not supported: Net|
|False|cv::dnn::readNetFromCaffe|String,String|retval type is not supported: Net|
|False|cv::dnn::readNetFromCaffe|vector_uchar,vector_uchar|retval type is not supported: Net|
|False|cv::dnn::readNetFromDarknet|String,String|retval type is not supported: Net|
|False|cv::dnn::readNetFromDarknet|vector_uchar,vector_uchar|retval type is not supported: Net|
|False|cv::dnn::readNetFromModelOptimizer|String,String|retval type is not supported: Net|
|False|cv::dnn::readNetFromModelOptimizer|vector_uchar,vector_uchar|retval type is not supported: Net|
|False|cv::dnn::readNetFromONNX|String|retval type is not supported: Net|
|False|cv::dnn::readNetFromONNX|vector_uchar|retval type is not supported: Net|
|False|cv::dnn::readNetFromTensorflow|String,String|retval type is not supported: Net|
|False|cv::dnn::readNetFromTensorflow|vector_uchar,vector_uchar|retval type is not supported: Net|
|False|cv::dnn::readNetFromTorch|String,bool,bool|retval type is not supported: Net|
|True|cv::dnn::readTensorFromONNX|String||
|True|cv::dnn::readTorchBlob|String,bool||
|False|cv::dnn::shrinkCaffeModel|String,String,vector_String|input argument type is not supported: layersTypes vector_String|
|True|cv::dnn::writeTextGraph|String,String||
|False|cv::dynafu::DynaFu::create|Ptr<Params>|retval type is not supported: Ptr<DynaFu>|
|False|cv::dynafu::Params::coarseParams||retval type is not supported: Ptr<Params>|
|False|cv::dynafu::Params::defaultParams||retval type is not supported: Ptr<Params>|
|False|cv::face::BIF::create|int,int|retval type is not supported: Ptr<BIF>|
|False|cv::face::EigenFaceRecognizer::create|int,double|retval type is not supported: Ptr<EigenFaceRecognizer>|
|False|cv::face::FisherFaceRecognizer::create|int,double|retval type is not supported: Ptr<FisherFaceRecognizer>|
|False|cv::face::LBPHFaceRecognizer::create|int,int,int,int,double|retval type is not supported: Ptr<LBPHFaceRecognizer>|
|False|cv::face::MACE::create|int|retval type is not supported: cv::Ptr<MACE>|
|False|cv::face::MACE::load|String,String|retval type is not supported: cv::Ptr<MACE>|
|False|cv::face::StandardCollector::create|double|retval type is not supported: Ptr<StandardCollector>|
|False|cv::face::createFacemarkAAM||retval type is not supported: Ptr<Facemark>|
|False|cv::face::createFacemarkKazemi||retval type is not supported: Ptr<Facemark>|
|False|cv::face::createFacemarkLBF||retval type is not supported: Ptr<Facemark>|
|True|cv::face::drawFacemarks|Mat,Mat,Scalar||
|False|cv::face::drawFacemarks|UMat,UMat,Scalar|input argument type is not supported: image UMat|
|True|cv::face::getFacesHAAR|Mat,Mat,String||
|False|cv::face::getFacesHAAR|UMat,UMat,String|input argument type is not supported: image UMat|
|False|cv::face::loadDatasetList|String,String,vector_String,vector_String|input argument type is not supported: images vector_String|
|True|cv::face::loadFacePoints|String,Mat,float||
|False|cv::face::loadFacePoints|String,UMat,float|input argument type is not supported: points UMat|
|False|cv::face::loadTrainingData|String,vector_String,Mat,char,float|input argument type is not supported: images vector_String|
|False|cv::face::loadTrainingData|String,vector_String,UMat,char,float|input argument type is not supported: images vector_String|
|False|cv::face::loadTrainingData|String,String,vector_String,Mat,float|input argument type is not supported: images vector_String|
|False|cv::face::loadTrainingData|String,String,vector_String,UMat,float|input argument type is not supported: images vector_String|
|False|cv::face::loadTrainingData|vector_String,vector_vector_Point2f,vector_String|input argument type is not supported: filename vector_String|
|False|cv::fisheye::calibrate|vector_Mat,vector_Mat,Size,Mat,Mat,vector_Mat,vector_Mat,int,TermCriteria|input argument type is not supported: criteria TermCriteria|
|False|cv::fisheye::calibrate|vector_UMat,vector_UMat,Size,UMat,UMat,vector_UMat,vector_UMat,int,TermCriteria|input argument type is not supported: objectPoints vector_UMat|
|True|cv::fisheye::distortPoints|Mat,Mat,Mat,Mat,double||
|False|cv::fisheye::distortPoints|UMat,UMat,UMat,UMat,double|input argument type is not supported: undistorted UMat|
|True|cv::fisheye::estimateNewCameraMatrixForUndistortRectify|Mat,Mat,Size,Mat,Mat,double,Size,double||
|False|cv::fisheye::estimateNewCameraMatrixForUndistortRectify|UMat,UMat,Size,UMat,UMat,double,Size,double|input argument type is not supported: K UMat|
|True|cv::fisheye::initUndistortRectifyMap|Mat,Mat,Mat,Mat,Size,int,Mat,Mat||
|False|cv::fisheye::initUndistortRectifyMap|UMat,UMat,UMat,UMat,Size,int,UMat,UMat|input argument type is not supported: K UMat|
|True|cv::fisheye::projectPoints|Mat,Mat,Mat,Mat,Mat,Mat,double,Mat||
|False|cv::fisheye::projectPoints|UMat,UMat,UMat,UMat,UMat,UMat,double,UMat|input argument type is not supported: objectPoints UMat|
|False|cv::fisheye::stereoCalibrate|vector_Mat,vector_Mat,vector_Mat,Mat,Mat,Mat,Mat,Size,Mat,Mat,int,TermCriteria|input argument type is not supported: criteria TermCriteria|
|False|cv::fisheye::stereoCalibrate|vector_UMat,vector_UMat,vector_UMat,UMat,UMat,UMat,UMat,Size,UMat,UMat,int,TermCriteria|input argument type is not supported: objectPoints vector_UMat|
|False|cv::fisheye::stereoRectify|Mat,Mat,Mat,Mat,Size,Mat,Mat,Mat,Mat,Mat,Mat,Mat,int,Size,double,double|too many mandatory arguments: 13|
|False|cv::fisheye::stereoRectify|UMat,UMat,UMat,UMat,Size,UMat,UMat,UMat,UMat,UMat,UMat,UMat,int,Size,double,double|input argument type is not supported: K1 UMat|
|True|cv::fisheye::undistortImage|Mat,Mat,Mat,Mat,Mat,Size||
|False|cv::fisheye::undistortImage|UMat,UMat,UMat,UMat,UMat,Size|input argument type is not supported: distorted UMat|
|True|cv::fisheye::undistortPoints|Mat,Mat,Mat,Mat,Mat,Mat||
|False|cv::fisheye::undistortPoints|UMat,UMat,UMat,UMat,UMat,UMat|input argument type is not supported: distorted UMat|
|False|cv::freetype::createFreeType2||retval type is not supported: Ptr<FreeType2>|
|True|cv::ft::FT02D_FL_process|Mat,int,Mat||
|False|cv::ft::FT02D_FL_process|UMat,int,UMat|input argument type is not supported: matrix UMat|
|True|cv::ft::FT02D_FL_process_float|Mat,int,Mat||
|False|cv::ft::FT02D_FL_process_float|UMat,int,UMat|input argument type is not supported: matrix UMat|
|True|cv::ft::FT02D_components|Mat,Mat,Mat,Mat||
|False|cv::ft::FT02D_components|UMat,UMat,UMat,UMat|input argument type is not supported: matrix UMat|
|True|cv::ft::FT02D_inverseFT|Mat,Mat,Mat,int,int||
|False|cv::ft::FT02D_inverseFT|UMat,UMat,UMat,int,int|input argument type is not supported: components UMat|
|True|cv::ft::FT02D_iteration|Mat,Mat,Mat,Mat,Mat,bool||
|False|cv::ft::FT02D_iteration|UMat,UMat,UMat,UMat,UMat,bool|input argument type is not supported: matrix UMat|
|True|cv::ft::FT02D_process|Mat,Mat,Mat,Mat||
|False|cv::ft::FT02D_process|UMat,UMat,UMat,UMat|input argument type is not supported: matrix UMat|
|True|cv::ft::FT12D_components|Mat,Mat,Mat||
|False|cv::ft::FT12D_components|UMat,UMat,UMat|input argument type is not supported: matrix UMat|
|True|cv::ft::FT12D_createPolynomMatrixHorizontal|int,Mat,int||
|False|cv::ft::FT12D_createPolynomMatrixHorizontal|int,UMat,int|input argument type is not supported: matrix UMat|
|True|cv::ft::FT12D_createPolynomMatrixVertical|int,Mat,int||
|False|cv::ft::FT12D_createPolynomMatrixVertical|int,UMat,int|input argument type is not supported: matrix UMat|
|True|cv::ft::FT12D_inverseFT|Mat,Mat,Mat,int,int||
|False|cv::ft::FT12D_inverseFT|UMat,UMat,UMat,int,int|input argument type is not supported: components UMat|
|True|cv::ft::FT12D_polynomial|Mat,Mat,Mat,Mat,Mat,Mat,Mat||
|False|cv::ft::FT12D_polynomial|UMat,UMat,UMat,UMat,UMat,UMat,UMat|input argument type is not supported: matrix UMat|
|True|cv::ft::FT12D_process|Mat,Mat,Mat,Mat||
|False|cv::ft::FT12D_process|UMat,UMat,UMat,UMat|input argument type is not supported: matrix UMat|
|True|cv::ft::createKernel|int,int,Mat,int||
|False|cv::ft::createKernel|int,int,UMat,int|input argument type is not supported: kernel UMat|
|True|cv::ft::createKernel|Mat,Mat,Mat,int||
|False|cv::ft::createKernel|UMat,UMat,UMat,int|input argument type is not supported: A UMat|
|True|cv::ft::filter|Mat,Mat,Mat||
|False|cv::ft::filter|UMat,UMat,UMat|input argument type is not supported: image UMat|
|True|cv::ft::inpaint|Mat,Mat,Mat,int,int,int||
|False|cv::ft::inpaint|UMat,UMat,UMat,int,int,int|input argument type is not supported: image UMat|
|False|cv::hfs::HfsSegment::create|int,int,float,int,float,int,float,int,int|retval type is not supported: Ptr<HfsSegment>|
|False|cv::img_hash::AverageHash::create||retval type is not supported: Ptr<AverageHash>|
|False|cv::img_hash::BlockMeanHash::create|int|retval type is not supported: Ptr<BlockMeanHash>|
|False|cv::img_hash::ColorMomentHash::create||retval type is not supported: Ptr<ColorMomentHash>|
|False|cv::img_hash::MarrHildrethHash::create|float,float|retval type is not supported: Ptr<MarrHildrethHash>|
|False|cv::img_hash::PHash::create||retval type is not supported: Ptr<PHash>|
|False|cv::img_hash::RadialVarianceHash::create|double,int|retval type is not supported: Ptr<RadialVarianceHash>|
|True|cv::img_hash::averageHash|Mat,Mat||
|False|cv::img_hash::averageHash|UMat,UMat|input argument type is not supported: inputArr UMat|
|True|cv::img_hash::blockMeanHash|Mat,Mat,int||
|False|cv::img_hash::blockMeanHash|UMat,UMat,int|input argument type is not supported: inputArr UMat|
|True|cv::img_hash::colorMomentHash|Mat,Mat||
|False|cv::img_hash::colorMomentHash|UMat,UMat|input argument type is not supported: inputArr UMat|
|True|cv::img_hash::marrHildrethHash|Mat,Mat,float,float||
|False|cv::img_hash::marrHildrethHash|UMat,UMat,float,float|input argument type is not supported: inputArr UMat|
|True|cv::img_hash::pHash|Mat,Mat||
|False|cv::img_hash::pHash|UMat,UMat|input argument type is not supported: inputArr UMat|
|True|cv::img_hash::radialVarianceHash|Mat,Mat,double,int||
|False|cv::img_hash::radialVarianceHash|UMat,UMat,double,int|input argument type is not supported: inputArr UMat|
|False|cv::ipp::getIppVersion||retval type is not supported: String|
|True|cv::ipp::setUseIPP|bool||
|True|cv::ipp::setUseIPP_NotExact|bool||
|True|cv::ipp::useIPP|||
|True|cv::ipp::useIPP_NotExact|||
|False|cv::kinfu::KinFu::create|Ptr<Params>|retval type is not supported: Ptr<KinFu>|
|False|cv::kinfu::Params::coarseParams||retval type is not supported: Ptr<Params>|
|False|cv::kinfu::Params::defaultParams||retval type is not supported: Ptr<Params>|
|False|cv::line_descriptor::BinaryDescriptor::createBinaryDescriptor||retval type is not supported: Ptr<BinaryDescriptor>|
|False|cv::line_descriptor::LSDDetector::createLSDDetector||retval type is not supported: Ptr<LSDDetector>|
|False|cv::line_descriptor::LSDDetector::createLSDDetector|LSDParam|retval type is not supported: Ptr<LSDDetector>|
|False|cv::line_descriptor::drawKeylines|Mat,vector_KeyLine,Mat,Scalar,int|input argument type is not supported: keylines vector_KeyLine|
|False|cv::line_descriptor::drawKeylines|Mat,vector_KeyLine,Mat,Scalar,int|input argument type is not supported: keylines vector_KeyLine|
|False|cv::line_descriptor::drawLineMatches|Mat,vector_KeyLine,Mat,vector_KeyLine,vector_DMatch,Mat,Scalar,Scalar,vector_char,int|input argument type is not supported: keylines1 vector_KeyLine|
|False|cv::line_descriptor::drawLineMatches|Mat,vector_KeyLine,Mat,vector_KeyLine,vector_DMatch,Mat,Scalar,Scalar,vector_char,int|input argument type is not supported: keylines1 vector_KeyLine|
|False|cv::linemod::ColorGradient::create|float,size_t,float|retval type is not supported: Ptr<ColorGradient>|
|False|cv::linemod::DepthNormal::create|int,int,size_t,int|retval type is not supported: Ptr<DepthNormal>|
|False|cv::linemod::Modality::create|String|retval type is not supported: Ptr<Modality>|
|False|cv::linemod::Modality::create|FileNode|retval type is not supported: Ptr<Modality>|
|True|cv::linemod::colormap|Mat,Mat||
|True|cv::linemod::colormap|Mat,Mat||
|False|cv::linemod::drawFeatures|Mat,vector_Template,Point2i,int|input argument type is not supported: templates vector_Template|
|False|cv::linemod::drawFeatures|UMat,vector_Template,Point2i,int|input argument type is not supported: img UMat|
|False|cv::linemod::getDefaultLINE||retval type is not supported: Ptr<linemod::Detector>|
|False|cv::linemod::getDefaultLINEMOD||retval type is not supported: Ptr<linemod::Detector>|
|False|cv::ml::ANN_MLP::create||retval type is not supported: Ptr<ANN_MLP>|
|False|cv::ml::ANN_MLP::load|String|retval type is not supported: Ptr<ANN_MLP>|
|False|cv::ml::Boost::create||retval type is not supported: Ptr<Boost>|
|False|cv::ml::Boost::load|String,String|retval type is not supported: Ptr<Boost>|
|False|cv::ml::DTrees::create||retval type is not supported: Ptr<DTrees>|
|False|cv::ml::DTrees::load|String,String|retval type is not supported: Ptr<DTrees>|
|False|cv::ml::EM::create||retval type is not supported: Ptr<EM>|
|False|cv::ml::EM::load|String,String|retval type is not supported: Ptr<EM>|
|False|cv::ml::KNearest::create||retval type is not supported: Ptr<KNearest>|
|False|cv::ml::KNearest::load|String|retval type is not supported: Ptr<KNearest>|
|False|cv::ml::LogisticRegression::create||retval type is not supported: Ptr<LogisticRegression>|
|False|cv::ml::LogisticRegression::load|String,String|retval type is not supported: Ptr<LogisticRegression>|
|False|cv::ml::NormalBayesClassifier::create||retval type is not supported: Ptr<NormalBayesClassifier>|
|False|cv::ml::NormalBayesClassifier::load|String,String|retval type is not supported: Ptr<NormalBayesClassifier>|
|False|cv::ml::ParamGrid::create|double,double,double|retval type is not supported: Ptr<ParamGrid>|
|False|cv::ml::RTrees::create||retval type is not supported: Ptr<RTrees>|
|False|cv::ml::RTrees::load|String,String|retval type is not supported: Ptr<RTrees>|
|False|cv::ml::SVMSGD::create||retval type is not supported: Ptr<SVMSGD>|
|False|cv::ml::SVMSGD::load|String,String|retval type is not supported: Ptr<SVMSGD>|
|False|cv::ml::SVM::create||retval type is not supported: Ptr<SVM>|
|False|cv::ml::SVM::getDefaultGridPtr|int|retval type is not supported: Ptr<ParamGrid>|
|False|cv::ml::SVM::load|String|retval type is not supported: Ptr<SVM>|
|False|cv::ml::TrainData::create|Mat,int,Mat,Mat,Mat,Mat,Mat|retval type is not supported: Ptr<TrainData>|
|False|cv::ml::TrainData::create|UMat,int,UMat,UMat,UMat,UMat,UMat|retval type is not supported: Ptr<TrainData>|
|True|cv::ml::TrainData::getSubMatrix|Mat,Mat,int||
|True|cv::ml::TrainData::getSubMatrix|Mat,Mat,int||
|True|cv::ml::TrainData::getSubVector|Mat,Mat||
|True|cv::ml::TrainData::getSubVector|Mat,Mat||
|True|cv::motempl::calcGlobalOrientation|Mat,Mat,Mat,double,double||
|False|cv::motempl::calcGlobalOrientation|UMat,UMat,UMat,double,double|input argument type is not supported: orientation UMat|
|True|cv::motempl::calcMotionGradient|Mat,Mat,Mat,double,double,int||
|False|cv::motempl::calcMotionGradient|UMat,UMat,UMat,double,double,int|input argument type is not supported: mhi UMat|
|False|cv::motempl::segmentMotion|Mat,Mat,vector_Rect,double,double|input argument type is not supported: boundingRects vector_Rect|
|False|cv::motempl::segmentMotion|UMat,UMat,vector_Rect,double,double|input argument type is not supported: mhi UMat|
|True|cv::motempl::updateMotionHistory|Mat,Mat,double,double||
|False|cv::motempl::updateMotionHistory|UMat,UMat,double,double|input argument type is not supported: silhouette UMat|
|False|cv::ocl::Device::getDefault||retval type is not supported: Device|
|True|cv::ocl::finish|||
|True|cv::ocl::haveAmdBlas|||
|True|cv::ocl::haveAmdFft|||
|True|cv::ocl::haveOpenCL|||
|True|cv::ocl::setUseOpenCL|bool||
|True|cv::ocl::useOpenCL|||
|False|cv::omnidir::calibrate|vector_Mat,vector_Mat,Size,Mat,Mat,Mat,vector_Mat,vector_Mat,int,TermCriteria,Mat|input argument type is not supported: criteria TermCriteria|
|False|cv::omnidir::calibrate|vector_UMat,vector_UMat,Size,UMat,UMat,UMat,vector_UMat,vector_UMat,int,TermCriteria,UMat|input argument type is not supported: objectPoints vector_UMat|
|False|cv::omnidir::initUndistortRectifyMap|Mat,Mat,Mat,Mat,Mat,Size,int,Mat,Mat,int|too many mandatory arguments: 10|
|False|cv::omnidir::initUndistortRectifyMap|UMat,UMat,UMat,UMat,UMat,Size,int,UMat,UMat,int|input argument type is not supported: K UMat|
|True|cv::omnidir::projectPoints|Mat,Mat,Mat,Mat,Mat,double,Mat,Mat||
|False|cv::omnidir::projectPoints|UMat,UMat,UMat,UMat,UMat,double,UMat,UMat|input argument type is not supported: objectPoints UMat|
|False|cv::omnidir::stereoCalibrate|vector_Mat,vector_Mat,vector_Mat,Size,Size,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,vector_Mat,vector_Mat,int,TermCriteria,Mat|input argument type is not supported: criteria TermCriteria|
|False|cv::omnidir::stereoCalibrate|vector_UMat,vector_UMat,vector_UMat,Size,Size,UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,vector_UMat,vector_UMat,int,TermCriteria,UMat|input argument type is not supported: objectPoints vector_UMat|
|False|cv::omnidir::stereoReconstruct|Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,int,int,int,Mat,Mat,Mat,Size,Mat,Mat,int|too many mandatory arguments: 16|
|False|cv::omnidir::stereoReconstruct|UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,UMat,int,int,int,UMat,UMat,UMat,Size,UMat,UMat,int|input argument type is not supported: image1 UMat|
|True|cv::omnidir::stereoRectify|Mat,Mat,Mat,Mat||
|False|cv::omnidir::stereoRectify|UMat,UMat,UMat,UMat|input argument type is not supported: R UMat|
|True|cv::omnidir::undistortImage|Mat,Mat,Mat,Mat,Mat,int,Mat,Size,Mat||
|False|cv::omnidir::undistortImage|UMat,UMat,UMat,UMat,UMat,int,UMat,Size,UMat|input argument type is not supported: distorted UMat|
|True|cv::omnidir::undistortPoints|Mat,Mat,Mat,Mat,Mat,Mat||
|False|cv::omnidir::undistortPoints|UMat,UMat,UMat,UMat,UMat,UMat|input argument type is not supported: distorted UMat|
|False|cv::optflow::DenseRLOFOpticalFlow::create|Ptr<RLOFOpticalFlowParameter>,float,Size,InterpolationType,int,float,float,int,int,bool,float,float,bool|retval type is not supported: Ptr<DenseRLOFOpticalFlow>|
|False|cv::optflow::DualTVL1OpticalFlow::create|double,double,double,int,int,double,int,int,double,double,int,bool|retval type is not supported: Ptr<DualTVL1OpticalFlow>|
|False|cv::optflow::RLOFOpticalFlowParameter::create||retval type is not supported: Ptr<RLOFOpticalFlowParameter>|
|False|cv::optflow::SparseRLOFOpticalFlow::create|Ptr<RLOFOpticalFlowParameter>,float|retval type is not supported: Ptr<SparseRLOFOpticalFlow>|
|False|cv::optflow::calcOpticalFlowDenseRLOF|Mat,Mat,Mat,Ptr<RLOFOpticalFlowParameter>,float,Size,InterpolationType,int,float,float,int,int,bool,float,float,bool|input argument type is not supported: rlofParam Ptr<RLOFOpticalFlowParameter>|
|False|cv::optflow::calcOpticalFlowDenseRLOF|UMat,UMat,UMat,Ptr<RLOFOpticalFlowParameter>,float,Size,InterpolationType,int,float,float,int,int,bool,float,float,bool|input argument type is not supported: I0 UMat|
|True|cv::optflow::calcOpticalFlowSF|Mat,Mat,Mat,int,int,int||
|False|cv::optflow::calcOpticalFlowSF|UMat,UMat,UMat,int,int,int|input argument type is not supported: from UMat|
|False|cv::optflow::calcOpticalFlowSF|Mat,Mat,Mat,int,int,int,double,double,int,double,double,double,int,double,double,double|too many mandatory arguments: 16|
|False|cv::optflow::calcOpticalFlowSF|UMat,UMat,UMat,int,int,int,double,double,int,double,double,double,int,double,double,double|input argument type is not supported: from UMat|
|False|cv::optflow::calcOpticalFlowSparseRLOF|Mat,Mat,Mat,Mat,Mat,Mat,Ptr<RLOFOpticalFlowParameter>,float|input argument type is not supported: rlofParam Ptr<RLOFOpticalFlowParameter>|
|False|cv::optflow::calcOpticalFlowSparseRLOF|UMat,UMat,UMat,UMat,UMat,UMat,Ptr<RLOFOpticalFlowParameter>,float|input argument type is not supported: prevImg UMat|
|True|cv::optflow::calcOpticalFlowSparseToDense|Mat,Mat,Mat,int,int,float,bool,float,float||
|False|cv::optflow::calcOpticalFlowSparseToDense|UMat,UMat,UMat,int,int,float,bool,float,float|input argument type is not supported: from UMat|
|False|cv::optflow::createOptFlow_DeepFlow||retval type is not supported: Ptr<DenseOpticalFlow>|
|False|cv::optflow::createOptFlow_DenseRLOF||retval type is not supported: Ptr<DenseOpticalFlow>|
|False|cv::optflow::createOptFlow_DualTVL1||retval type is not supported: Ptr<DualTVL1OpticalFlow>|
|False|cv::optflow::createOptFlow_Farneback||retval type is not supported: Ptr<DenseOpticalFlow>|
|False|cv::optflow::createOptFlow_PCAFlow||retval type is not supported: Ptr<DenseOpticalFlow>|
|False|cv::optflow::createOptFlow_SimpleFlow||retval type is not supported: Ptr<DenseOpticalFlow>|
|False|cv::optflow::createOptFlow_SparseRLOF||retval type is not supported: Ptr<SparseOpticalFlow>|
|False|cv::optflow::createOptFlow_SparseToDense||retval type is not supported: Ptr<DenseOpticalFlow>|
|False|cv::plot::Plot2d::create|Mat|retval type is not supported: Ptr<Plot2d>|
|False|cv::plot::Plot2d::create|UMat|retval type is not supported: Ptr<Plot2d>|
|False|cv::plot::Plot2d::create|Mat,Mat|retval type is not supported: Ptr<Plot2d>|
|False|cv::plot::Plot2d::create|UMat,UMat|retval type is not supported: Ptr<Plot2d>|
|True|cv::ppf_match_3d::addNoisePC|Mat,double||
|True|cv::ppf_match_3d::addNoisePC|Mat,double||
|False|cv::ppf_match_3d::computeNormalsPC3d|Mat,Mat,int,bool,Vec3f|input argument type is not supported: viewpoint Vec3f|
|False|cv::ppf_match_3d::computeNormalsPC3d|Mat,Mat,int,bool,Vec3f|input argument type is not supported: viewpoint Vec3f|
|False|cv::ppf_match_3d::getRandomPose|Matx44d|input argument type is not supported: Pose Matx44d|
|False|cv::ppf_match_3d::loadPLYSimple|c_string,int|input argument type is not supported: fileName c_string|
|False|cv::ppf_match_3d::samplePCByQuantization|Mat,Vec2f,Vec2f,Vec2f,float,int|input argument type is not supported: xrange Vec2f|
|False|cv::ppf_match_3d::samplePCByQuantization|Mat,Vec2f,Vec2f,Vec2f,float,int|input argument type is not supported: xrange Vec2f|
|False|cv::ppf_match_3d::transformPCPose|Mat,Matx44d|input argument type is not supported: Pose Matx44d|
|False|cv::ppf_match_3d::transformPCPose|Mat,Matx44d|input argument type is not supported: Pose Matx44d|
|False|cv::ppf_match_3d::writePLY|Mat,c_string|input argument type is not supported: fileName c_string|
|False|cv::ppf_match_3d::writePLY|Mat,c_string|input argument type is not supported: fileName c_string|
|False|cv::ppf_match_3d::writePLYVisibleNormals|Mat,c_string|input argument type is not supported: fileName c_string|
|False|cv::ppf_match_3d::writePLYVisibleNormals|Mat,c_string|input argument type is not supported: fileName c_string|
|False|cv::quality::QualityBRISQUE::compute|Mat,String,String|retval type is not supported: cv::Scalar|
|False|cv::quality::QualityBRISQUE::compute|UMat,String,String|retval type is not supported: cv::Scalar|
|True|cv::quality::QualityBRISQUE::computeFeatures|Mat,Mat||
|False|cv::quality::QualityBRISQUE::computeFeatures|UMat,UMat|input argument type is not supported: img UMat|
|False|cv::quality::QualityBRISQUE::create|String,String|retval type is not supported: Ptr<QualityBRISQUE>|
|False|cv::quality::QualityBRISQUE::create|Ptr<ml::SVM>,Mat|retval type is not supported: Ptr<QualityBRISQUE>|
|False|cv::quality::QualityBRISQUE::create|Ptr<ml::SVM>,Mat|retval type is not supported: Ptr<QualityBRISQUE>|
|False|cv::quality::QualityGMSD::compute|Mat,Mat,Mat|retval type is not supported: cv::Scalar|
|False|cv::quality::QualityGMSD::compute|UMat,UMat,UMat|retval type is not supported: cv::Scalar|
|False|cv::quality::QualityGMSD::create|Mat|retval type is not supported: Ptr<QualityGMSD>|
|False|cv::quality::QualityGMSD::create|UMat|retval type is not supported: Ptr<QualityGMSD>|
|False|cv::quality::QualityMSE::compute|Mat,Mat,Mat|retval type is not supported: cv::Scalar|
|False|cv::quality::QualityMSE::compute|UMat,UMat,UMat|retval type is not supported: cv::Scalar|
|False|cv::quality::QualityMSE::create|Mat|retval type is not supported: Ptr<QualityMSE>|
|False|cv::quality::QualityMSE::create|UMat|retval type is not supported: Ptr<QualityMSE>|
|False|cv::quality::QualityPSNR::compute|Mat,Mat,Mat,double|retval type is not supported: cv::Scalar|
|False|cv::quality::QualityPSNR::compute|UMat,UMat,UMat,double|retval type is not supported: cv::Scalar|
|False|cv::quality::QualityPSNR::create|Mat,double|retval type is not supported: Ptr<QualityPSNR>|
|False|cv::quality::QualityPSNR::create|UMat,double|retval type is not supported: Ptr<QualityPSNR>|
|False|cv::quality::QualitySSIM::compute|Mat,Mat,Mat|retval type is not supported: cv::Scalar|
|False|cv::quality::QualitySSIM::compute|UMat,UMat,UMat|retval type is not supported: cv::Scalar|
|False|cv::quality::QualitySSIM::create|Mat|retval type is not supported: Ptr<QualitySSIM>|
|False|cv::quality::QualitySSIM::create|UMat|retval type is not supported: Ptr<QualitySSIM>|
|False|cv::reg::MapTypeCaster::toAffine|Ptr<Map>|retval type is not supported: Ptr<MapAffine>|
|False|cv::reg::MapTypeCaster::toProjec|Ptr<Map>|retval type is not supported: Ptr<MapProjec>|
|False|cv::reg::MapTypeCaster::toShift|Ptr<Map>|retval type is not supported: Ptr<MapShift>|
|False|cv::rgbd::DepthCleaner::create|int,int,int|retval type is not supported: Ptr<DepthCleaner>|
|False|cv::rgbd::FastICPOdometry::create|Mat,float,float,float,float,int,vector_int|retval type is not supported: Ptr<FastICPOdometry>|
|False|cv::rgbd::FastICPOdometry::create|Mat,float,float,float,float,int,vector_int|retval type is not supported: Ptr<FastICPOdometry>|
|False|cv::rgbd::ICPOdometry::create|Mat,float,float,float,float,vector_int,int|retval type is not supported: Ptr<ICPOdometry>|
|False|cv::rgbd::ICPOdometry::create|Mat,float,float,float,float,vector_int,int|retval type is not supported: Ptr<ICPOdometry>|
|False|cv::rgbd::OdometryFrame::create|Mat,Mat,Mat,Mat,int|retval type is not supported: Ptr<OdometryFrame>|
|False|cv::rgbd::OdometryFrame::create|Mat,Mat,Mat,Mat,int|retval type is not supported: Ptr<OdometryFrame>|
|False|cv::rgbd::Odometry::create|String|retval type is not supported: Ptr<Odometry>|
|False|cv::rgbd::RgbdFrame::create|Mat,Mat,Mat,Mat,int|retval type is not supported: Ptr<RgbdFrame>|
|False|cv::rgbd::RgbdFrame::create|Mat,Mat,Mat,Mat,int|retval type is not supported: Ptr<RgbdFrame>|
|False|cv::rgbd::RgbdICPOdometry::create|Mat,float,float,float,float,vector_int,vector_float,int|retval type is not supported: Ptr<RgbdICPOdometry>|
|False|cv::rgbd::RgbdICPOdometry::create|Mat,float,float,float,float,vector_int,vector_float,int|retval type is not supported: Ptr<RgbdICPOdometry>|
|False|cv::rgbd::RgbdNormals::create|int,int,int,Mat,int,int|retval type is not supported: Ptr<RgbdNormals>|
|False|cv::rgbd::RgbdNormals::create|int,int,int,UMat,int,int|retval type is not supported: Ptr<RgbdNormals>|
|False|cv::rgbd::RgbdOdometry::create|Mat,float,float,float,vector_int,vector_float,float,int|retval type is not supported: Ptr<RgbdOdometry>|
|False|cv::rgbd::RgbdOdometry::create|Mat,float,float,float,vector_int,vector_float,float,int|retval type is not supported: Ptr<RgbdOdometry>|
|False|cv::rgbd::RgbdPlane::create|int,int,int,double,double,double,double|retval type is not supported: Ptr<RgbdPlane>|
|True|cv::rgbd::depthTo3d|Mat,Mat,Mat,Mat||
|False|cv::rgbd::depthTo3d|UMat,UMat,UMat,UMat|input argument type is not supported: depth UMat|
|True|cv::rgbd::depthTo3dSparse|Mat,Mat,Mat,Mat||
|False|cv::rgbd::depthTo3dSparse|UMat,UMat,UMat,UMat|input argument type is not supported: depth UMat|
|True|cv::rgbd::registerDepth|Mat,Mat,Mat,Mat,Mat,Size,Mat,bool||
|False|cv::rgbd::registerDepth|UMat,UMat,UMat,UMat,UMat,Size,UMat,bool|input argument type is not supported: unregisteredCameraMatrix UMat|
|True|cv::rgbd::rescaleDepth|Mat,int,Mat||
|False|cv::rgbd::rescaleDepth|UMat,int,UMat|input argument type is not supported: in UMat|
|True|cv::rgbd::warpFrame|Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat,Mat||
|False|cv::rgbd::warpFrame|Mat,Mat,Mat,Mat,Mat,Mat,UMat,UMat,UMat|input argument type is not supported: warpedImage UMat|
|False|cv::saliency::MotionSaliencyBinWangApr2014::create||retval type is not supported: Ptr<MotionSaliencyBinWangApr2014>|
|False|cv::saliency::ObjectnessBING::create||retval type is not supported: Ptr<ObjectnessBING>|
|False|cv::saliency::StaticSaliencyFineGrained::create||retval type is not supported: Ptr<StaticSaliencyFineGrained>|
|False|cv::saliency::StaticSaliencySpectralResidual::create||retval type is not supported: Ptr<StaticSaliencySpectralResidual>|
|True|cv::samples::addSamplesDataSearchPath|String||
|True|cv::samples::addSamplesDataSearchSubDirectory|String||
|False|cv::samples::findFile|String,bool,bool|retval type is not supported: cv::String|
|False|cv::samples::findFileOrKeep|String,bool|retval type is not supported: cv::String|
|False|cv::structured_light::GrayCodePattern::create|int,int|retval type is not supported: Ptr<GrayCodePattern>|
|False|cv::structured_light::SinusoidalPattern::create|Ptr<SinusoidalPattern::Params>|retval type is not supported: Ptr<SinusoidalPattern>|
|False|cv::text::OCRBeamSearchDecoder::create|Ptr<OCRBeamSearchDecoder::ClassifierCallback>,String,Mat,Mat,int,int|retval type is not supported: Ptr<OCRBeamSearchDecoder>|
|False|cv::text::OCRBeamSearchDecoder::create|Ptr<OCRBeamSearchDecoder::ClassifierCallback>,String,UMat,UMat,int,int|retval type is not supported: Ptr<OCRBeamSearchDecoder>|
|False|cv::text::OCRBeamSearchDecoder::create|String,String,Mat,Mat,int,int|retval type is not supported: Ptr<OCRBeamSearchDecoder>|
|False|cv::text::OCRBeamSearchDecoder::create|String,String,UMat,UMat,int,int|retval type is not supported: Ptr<OCRBeamSearchDecoder>|
|False|cv::text::OCRHMMDecoder::create|Ptr<OCRHMMDecoder::ClassifierCallback>,String,Mat,Mat,int|retval type is not supported: Ptr<OCRHMMDecoder>|
|False|cv::text::OCRHMMDecoder::create|Ptr<OCRHMMDecoder::ClassifierCallback>,String,UMat,UMat,int|retval type is not supported: Ptr<OCRHMMDecoder>|
|False|cv::text::OCRHMMDecoder::create|String,String,Mat,Mat,int,int|retval type is not supported: Ptr<OCRHMMDecoder>|
|False|cv::text::OCRHMMDecoder::create|String,String,UMat,UMat,int,int|retval type is not supported: Ptr<OCRHMMDecoder>|
|False|cv::text::OCRTesseract::create|c_string,c_string,c_string,int,int|retval type is not supported: Ptr<OCRTesseract>|
|False|cv::text::TextDetectorCNN::create|String,String|retval type is not supported: Ptr<TextDetectorCNN>|
|True|cv::text::computeNMChannels|Mat,vector_Mat,int||
|False|cv::text::computeNMChannels|UMat,vector_UMat,int|input argument type is not supported: _src UMat|
|False|cv::text::createERFilterNM1|Ptr<ERFilter::Callback>,int,float,float,float,bool,float|retval type is not supported: Ptr<ERFilter>|
|False|cv::text::createERFilterNM1|String,int,float,float,float,bool,float|retval type is not supported: Ptr<ERFilter>|
|False|cv::text::createERFilterNM2|Ptr<ERFilter::Callback>,float|retval type is not supported: Ptr<ERFilter>|
|False|cv::text::createERFilterNM2|String,float|retval type is not supported: Ptr<ERFilter>|
|False|cv::text::createOCRHMMTransitionsTable|String,vector_String|input argument type is not supported: lexicon vector_String|
|False|cv::text::detectRegions|Mat,Ptr<ERFilter>,Ptr<ERFilter>,vector_vector_Point|input argument type is not supported: er_filter1 Ptr<ERFilter>|
|False|cv::text::detectRegions|UMat,Ptr<ERFilter>,Ptr<ERFilter>,vector_vector_Point|input argument type is not supported: image UMat|
|False|cv::text::detectRegions|Mat,Ptr<ERFilter>,Ptr<ERFilter>,vector_Rect,int,String,float|input argument type is not supported: er_filter1 Ptr<ERFilter>|
|False|cv::text::detectRegions|UMat,Ptr<ERFilter>,Ptr<ERFilter>,vector_Rect,int,String,float|input argument type is not supported: image UMat|
|False|cv::text::erGrouping|Mat,Mat,vector_vector_Point,vector_Rect,int,String,float|input argument type is not supported: regions vector_vector_Point|
|False|cv::text::erGrouping|UMat,UMat,vector_vector_Point,vector_Rect,int,String,float|input argument type is not supported: image UMat|
|False|cv::text::loadClassifierNM1|String|retval type is not supported: Ptr<ERFilter::Callback>|
|False|cv::text::loadClassifierNM2|String|retval type is not supported: Ptr<ERFilter::Callback>|
|False|cv::text::loadOCRBeamSearchClassifierCNN|String|retval type is not supported: Ptr<OCRBeamSearchDecoder::ClassifierCallback>|
|False|cv::text::loadOCRHMMClassifier|String,int|retval type is not supported: Ptr<OCRHMMDecoder::ClassifierCallback>|
|False|cv::text::loadOCRHMMClassifierCNN|String|retval type is not supported: Ptr<OCRHMMDecoder::ClassifierCallback>|
|False|cv::text::loadOCRHMMClassifierNM|String|retval type is not supported: Ptr<OCRHMMDecoder::ClassifierCallback>|
|False|cv::utils::dumpBool|bool|retval type is not supported: String|
|False|cv::utils::dumpCString|c_string|retval type is not supported: String|
|False|cv::utils::dumpDouble|double|retval type is not supported: String|
|False|cv::utils::dumpFloat|float|retval type is not supported: String|
|False|cv::utils::dumpInputArray|Mat|retval type is not supported: String|
|False|cv::utils::dumpInputArray|UMat|retval type is not supported: String|
|False|cv::utils::dumpInputArrayOfArrays|vector_Mat|retval type is not supported: String|
|False|cv::utils::dumpInputArrayOfArrays|vector_UMat|retval type is not supported: String|
|False|cv::utils::dumpInputOutputArray|Mat|retval type is not supported: String|
|False|cv::utils::dumpInputOutputArray|UMat|retval type is not supported: String|
|False|cv::utils::dumpInputOutputArrayOfArrays|vector_Mat|retval type is not supported: String|
|False|cv::utils::dumpInputOutputArrayOfArrays|vector_UMat|retval type is not supported: String|
|False|cv::utils::dumpInt|int|retval type is not supported: String|
|False|cv::utils::dumpSizeT|size_t|retval type is not supported: String|
|False|cv::utils::testAsyncArray|Mat|retval type is not supported: AsyncArray|
|False|cv::utils::testAsyncArray|UMat|retval type is not supported: AsyncArray|
|False|cv::utils::testAsyncException||retval type is not supported: AsyncArray|
|False|cv::videoio_registry::getBackendName|VideoCaptureAPIs|retval type is not supported: cv::String|
|False|cv::videoio_registry::getBackends||retval type is not supported: std::vector<VideoCaptureAPIs>|
|False|cv::videoio_registry::getCameraBackends||retval type is not supported: std::vector<VideoCaptureAPIs>|
|False|cv::videoio_registry::getStreamBackends||retval type is not supported: std::vector<VideoCaptureAPIs>|
|False|cv::videoio_registry::getWriterBackends||retval type is not supported: std::vector<VideoCaptureAPIs>|
|False|cv::ximgproc::AdaptiveManifoldFilter::create||retval type is not supported: Ptr<AdaptiveManifoldFilter>|
|True|cv::ximgproc::FastHoughTransform|Mat,Mat,int,int,int,int||
|False|cv::ximgproc::FastHoughTransform|UMat,UMat,int,int,int,int|input argument type is not supported: src UMat|
|True|cv::ximgproc::GradientDericheX|Mat,Mat,double,double||
|False|cv::ximgproc::GradientDericheX|UMat,UMat,double,double|input argument type is not supported: op UMat|
|True|cv::ximgproc::GradientDericheY|Mat,Mat,double,double||
|False|cv::ximgproc::GradientDericheY|UMat,UMat,double,double|input argument type is not supported: op UMat|
|False|cv::ximgproc::HoughPoint2Line|Point,Mat,int,int,int|retval type is not supported: Vec4i|
|False|cv::ximgproc::HoughPoint2Line|Point,UMat,int,int,int|retval type is not supported: Vec4i|
|True|cv::ximgproc::PeiLinNormalization|Mat,Mat||
|False|cv::ximgproc::PeiLinNormalization|UMat,UMat|input argument type is not supported: I UMat|
|False|cv::ximgproc::RidgeDetectionFilter::create|int,int,int,int,int,double,double,int|retval type is not supported: Ptr<RidgeDetectionFilter>|
|True|cv::ximgproc::amFilter|Mat,Mat,Mat,double,double,bool||
|False|cv::ximgproc::amFilter|UMat,UMat,UMat,double,double,bool|input argument type is not supported: joint UMat|
|True|cv::ximgproc::anisotropicDiffusion|Mat,Mat,float,float,int||
|False|cv::ximgproc::anisotropicDiffusion|UMat,UMat,float,float,int|input argument type is not supported: src UMat|
|True|cv::ximgproc::bilateralTextureFilter|Mat,Mat,int,int,double,double||
|False|cv::ximgproc::bilateralTextureFilter|UMat,UMat,int,int,double,double|input argument type is not supported: src UMat|
|True|cv::ximgproc::colorMatchTemplate|Mat,Mat,Mat||
|False|cv::ximgproc::colorMatchTemplate|UMat,UMat,UMat|input argument type is not supported: img UMat|
|True|cv::ximgproc::contourSampling|Mat,Mat,int||
|False|cv::ximgproc::contourSampling|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::ximgproc::covarianceEstimation|Mat,Mat,int,int||
|False|cv::ximgproc::covarianceEstimation|UMat,UMat,int,int|input argument type is not supported: src UMat|
|False|cv::ximgproc::createAMFilter|double,double,bool|retval type is not supported: Ptr<AdaptiveManifoldFilter>|
|False|cv::ximgproc::createContourFitting|int,int|retval type is not supported: Ptr<ContourFitting>|
|False|cv::ximgproc::createDTFilter|Mat,double,double,int,int|retval type is not supported: Ptr<DTFilter>|
|False|cv::ximgproc::createDTFilter|UMat,double,double,int,int|retval type is not supported: Ptr<DTFilter>|
|False|cv::ximgproc::createDisparityWLSFilter|Ptr<StereoMatcher>|retval type is not supported: Ptr<DisparityWLSFilter>|
|False|cv::ximgproc::createDisparityWLSFilterGeneric|bool|retval type is not supported: Ptr<DisparityWLSFilter>|
|False|cv::ximgproc::createEdgeAwareInterpolator||retval type is not supported: Ptr<EdgeAwareInterpolator>|
|False|cv::ximgproc::createEdgeBoxes|float,float,float,float,int,float,float,float,float,float,float,float|retval type is not supported: Ptr<EdgeBoxes>|
|False|cv::ximgproc::createFastBilateralSolverFilter|Mat,double,double,double,double,int,double|retval type is not supported: Ptr<FastBilateralSolverFilter>|
|False|cv::ximgproc::createFastBilateralSolverFilter|UMat,double,double,double,double,int,double|retval type is not supported: Ptr<FastBilateralSolverFilter>|
|False|cv::ximgproc::createFastGlobalSmootherFilter|Mat,double,double,double,int|retval type is not supported: Ptr<FastGlobalSmootherFilter>|
|False|cv::ximgproc::createFastGlobalSmootherFilter|UMat,double,double,double,int|retval type is not supported: Ptr<FastGlobalSmootherFilter>|
|False|cv::ximgproc::createFastLineDetector|int,float,double,double,int,bool|retval type is not supported: Ptr<FastLineDetector>|
|False|cv::ximgproc::createGuidedFilter|Mat,int,double|retval type is not supported: Ptr<GuidedFilter>|
|False|cv::ximgproc::createGuidedFilter|UMat,int,double|retval type is not supported: Ptr<GuidedFilter>|
|True|cv::ximgproc::createQuaternionImage|Mat,Mat||
|False|cv::ximgproc::createQuaternionImage|UMat,UMat|input argument type is not supported: img UMat|
|False|cv::ximgproc::createRFFeatureGetter||retval type is not supported: Ptr<RFFeatureGetter>|
|False|cv::ximgproc::createRICInterpolator||retval type is not supported: Ptr<RICInterpolator>|
|False|cv::ximgproc::createRightMatcher|Ptr<StereoMatcher>|retval type is not supported: Ptr<StereoMatcher>|
|False|cv::ximgproc::createStructuredEdgeDetection|String,Ptr<RFFeatureGetter>|retval type is not supported: Ptr<StructuredEdgeDetection>|
|False|cv::ximgproc::createSuperpixelLSC|Mat,int,float|retval type is not supported: Ptr<SuperpixelLSC>|
|False|cv::ximgproc::createSuperpixelLSC|UMat,int,float|retval type is not supported: Ptr<SuperpixelLSC>|
|False|cv::ximgproc::createSuperpixelSEEDS|int,int,int,int,int,int,int,bool|retval type is not supported: Ptr<SuperpixelSEEDS>|
|False|cv::ximgproc::createSuperpixelSLIC|Mat,int,int,float|retval type is not supported: Ptr<SuperpixelSLIC>|
|False|cv::ximgproc::createSuperpixelSLIC|UMat,int,int,float|retval type is not supported: Ptr<SuperpixelSLIC>|
|True|cv::ximgproc::dtFilter|Mat,Mat,Mat,double,double,int,int||
|False|cv::ximgproc::dtFilter|UMat,UMat,UMat,double,double,int,int|input argument type is not supported: guide UMat|
|True|cv::ximgproc::edgePreservingFilter|Mat,Mat,int,double||
|False|cv::ximgproc::edgePreservingFilter|UMat,UMat,int,double|input argument type is not supported: src UMat|
|True|cv::ximgproc::fastBilateralSolverFilter|Mat,Mat,Mat,Mat,double,double,double,double,int,double||
|False|cv::ximgproc::fastBilateralSolverFilter|UMat,UMat,UMat,UMat,double,double,double,double,int,double|input argument type is not supported: guide UMat|
|True|cv::ximgproc::fastGlobalSmootherFilter|Mat,Mat,Mat,double,double,double,int||
|False|cv::ximgproc::fastGlobalSmootherFilter|UMat,UMat,UMat,double,double,double,int|input argument type is not supported: guide UMat|
|True|cv::ximgproc::fourierDescriptor|Mat,Mat,int,int||
|False|cv::ximgproc::fourierDescriptor|UMat,UMat,int,int|input argument type is not supported: src UMat|
|True|cv::ximgproc::guidedFilter|Mat,Mat,Mat,int,double,int||
|False|cv::ximgproc::guidedFilter|UMat,UMat,UMat,int,double,int|input argument type is not supported: guide UMat|
|True|cv::ximgproc::jointBilateralFilter|Mat,Mat,Mat,int,double,double,int||
|False|cv::ximgproc::jointBilateralFilter|UMat,UMat,UMat,int,double,double,int|input argument type is not supported: joint UMat|
|True|cv::ximgproc::l0Smooth|Mat,Mat,double,double||
|False|cv::ximgproc::l0Smooth|UMat,UMat,double,double|input argument type is not supported: src UMat|
|True|cv::ximgproc::niBlackThreshold|Mat,Mat,double,int,int,double,int||
|False|cv::ximgproc::niBlackThreshold|UMat,UMat,double,int,int,double,int|input argument type is not supported: _src UMat|
|True|cv::ximgproc::qconj|Mat,Mat||
|False|cv::ximgproc::qconj|UMat,UMat|input argument type is not supported: qimg UMat|
|True|cv::ximgproc::qdft|Mat,Mat,int,bool||
|False|cv::ximgproc::qdft|UMat,UMat,int,bool|input argument type is not supported: img UMat|
|True|cv::ximgproc::qmultiply|Mat,Mat,Mat||
|False|cv::ximgproc::qmultiply|UMat,UMat,UMat|input argument type is not supported: src1 UMat|
|True|cv::ximgproc::qunitary|Mat,Mat||
|False|cv::ximgproc::qunitary|UMat,UMat|input argument type is not supported: qimg UMat|
|True|cv::ximgproc::rollingGuidanceFilter|Mat,Mat,int,double,double,int,int||
|False|cv::ximgproc::rollingGuidanceFilter|UMat,UMat,int,double,double,int,int|input argument type is not supported: src UMat|
|True|cv::ximgproc::thinning|Mat,Mat,int||
|False|cv::ximgproc::thinning|UMat,UMat,int|input argument type is not supported: src UMat|
|True|cv::ximgproc::transformFD|Mat,Mat,Mat,bool||
|False|cv::ximgproc::transformFD|UMat,UMat,UMat,bool|input argument type is not supported: src UMat|
|True|cv::ximgproc::weightedMedianFilter|Mat,Mat,Mat,int,double,int,Mat||
|False|cv::ximgproc::weightedMedianFilter|UMat,UMat,UMat,int,double,int,UMat|input argument type is not supported: joint UMat|
|False|cv::ximgproc::segmentation::createGraphSegmentation|double,float,int|retval type is not supported: Ptr<GraphSegmentation>|
|False|cv::ximgproc::segmentation::createSelectiveSearchSegmentation||retval type is not supported: Ptr<SelectiveSearchSegmentation>|
|False|cv::ximgproc::segmentation::createSelectiveSearchSegmentationStrategyColor||retval type is not supported: Ptr<SelectiveSearchSegmentationStrategyColor>|
|False|cv::ximgproc::segmentation::createSelectiveSearchSegmentationStrategyFill||retval type is not supported: Ptr<SelectiveSearchSegmentationStrategyFill>|
|False|cv::ximgproc::segmentation::createSelectiveSearchSegmentationStrategyMultiple||retval type is not supported: Ptr<SelectiveSearchSegmentationStrategyMultiple>|
|False|cv::ximgproc::segmentation::createSelectiveSearchSegmentationStrategyMultiple|Ptr<SelectiveSearchSegmentationStrategy>|retval type is not supported: Ptr<SelectiveSearchSegmentationStrategyMultiple>|
|False|cv::ximgproc::segmentation::createSelectiveSearchSegmentationStrategyMultiple|Ptr<SelectiveSearchSegmentationStrategy>,Ptr<SelectiveSearchSegmentationStrategy>|retval type is not supported: Ptr<SelectiveSearchSegmentationStrategyMultiple>|
|False|cv::ximgproc::segmentation::createSelectiveSearchSegmentationStrategyMultiple|Ptr<SelectiveSearchSegmentationStrategy>,Ptr<SelectiveSearchSegmentationStrategy>,Ptr<SelectiveSearchSegmentationStrategy>|retval type is not supported: Ptr<SelectiveSearchSegmentationStrategyMultiple>|
|False|cv::ximgproc::segmentation::createSelectiveSearchSegmentationStrategyMultiple|Ptr<SelectiveSearchSegmentationStrategy>,Ptr<SelectiveSearchSegmentationStrategy>,Ptr<SelectiveSearchSegmentationStrategy>,Ptr<SelectiveSearchSegmentationStrategy>|retval type is not supported: Ptr<SelectiveSearchSegmentationStrategyMultiple>|
|False|cv::ximgproc::segmentation::createSelectiveSearchSegmentationStrategySize||retval type is not supported: Ptr<SelectiveSearchSegmentationStrategySize>|
|False|cv::ximgproc::segmentation::createSelectiveSearchSegmentationStrategyTexture||retval type is not supported: Ptr<SelectiveSearchSegmentationStrategyTexture>|
|True|cv::xphoto::applyChannelGains|Mat,Mat,float,float,float||
|False|cv::xphoto::applyChannelGains|UMat,UMat,float,float,float|input argument type is not supported: src UMat|
|False|cv::xphoto::bm3dDenoising|Mat,Mat,Mat,float,int,int,int,int,int,int,float,int,int,int|too many optional arguments: 11|
|False|cv::xphoto::bm3dDenoising|UMat,UMat,UMat,float,int,int,int,int,int,int,float,int,int,int|input argument type is not supported: src UMat|
|False|cv::xphoto::bm3dDenoising|Mat,Mat,float,int,int,int,int,int,int,float,int,int,int|too many optional arguments: 11|
|False|cv::xphoto::bm3dDenoising|UMat,UMat,float,int,int,int,int,int,int,float,int,int,int|input argument type is not supported: src UMat|
|False|cv::xphoto::createGrayworldWB||retval type is not supported: Ptr<GrayworldWB>|
|False|cv::xphoto::createLearningBasedWB|String|retval type is not supported: Ptr<LearningBasedWB>|
|False|cv::xphoto::createSimpleWB||retval type is not supported: Ptr<SimpleWB>|
|False|cv::xphoto::createTonemapDurand|float,float,float,float,float|retval type is not supported: Ptr<TonemapDurand>|
|True|cv::xphoto::dctDenoising|Mat,Mat,double,int||
|True|cv::xphoto::dctDenoising|Mat,Mat,double,int||
|True|cv::xphoto::inpaint|Mat,Mat,Mat,int||
|True|cv::xphoto::inpaint|Mat,Mat,Mat,int||
|True|cv::xphoto::oilPainting|Mat,Mat,int,int,int||
|False|cv::xphoto::oilPainting|UMat,UMat,int,int,int|input argument type is not supported: src UMat|
|True|cv::xphoto::oilPainting|Mat,Mat,int,int||
|False|cv::xphoto::oilPainting|UMat,UMat,int,int|input argument type is not supported: src UMat|
