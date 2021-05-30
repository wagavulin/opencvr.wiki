## Supported functions

Version: `f7e893e51a38b39b8f8e458d97c55c847be22d52` (2021/05/30)

* `void cv::Canny(Mat, Mat, double, double, int, bool)`
* `void cv::Canny(Mat, Mat, Mat, double, double, bool)`
* `void cv::GaussianBlur(Mat, Mat, Size, double, double, int)`
* `void cv::HoughCircles(Mat, Mat, int, double, double, double, double, int, int)`
* `void cv::HoughLines(Mat, Mat, double, double, int, double, double, double, double)`
* `void cv::HoughLinesP(Mat, Mat, double, double, int, double, double)`
* `void cv::HoughLinesWithAccumulator(Mat, Mat, double, double, int, double, double, double, double)`
* `void cv::LUT(Mat, Mat, Mat)`
* `void cv::Laplacian(Mat, Mat, int, int, double, double, int)`
* `void cv::PCABackProject(Mat, Mat, Mat, Mat)`
* `void cv::PCACompute(Mat, Mat, Mat, int)`
* `void cv::PCACompute(Mat, Mat, Mat, double)`
* `void cv::PCACompute(Mat, Mat, Mat, Mat, int)`
* `void cv::PCACompute(Mat, Mat, Mat, Mat, double)`
* `void cv::PCAProject(Mat, Mat, Mat, Mat)`
* `void cv::Rodrigues(Mat, Mat, Mat)`
* `void cv::SVBackSubst(Mat, Mat, Mat, Mat, Mat)`
* `void cv::SVDecomp(Mat, Mat, Mat, Mat, int)`
* `void cv::Scharr(Mat, Mat, int, int, int, double, double, int)`
* `void cv::Sobel(Mat, Mat, int, int, int, int, double, double, int)`
* `void cv::absdiff(Mat, Mat, Mat)`
* `void cv::accumulate(Mat, Mat, Mat)`
* `void cv::accumulateProduct(Mat, Mat, Mat, Mat)`
* `void cv::accumulateSquare(Mat, Mat, Mat)`
* `void cv::accumulateWeighted(Mat, Mat, double, Mat)`
* `void cv::adaptiveThreshold(Mat, Mat, double, int, int, int, double)`
* `void cv::add(Mat, Mat, Mat, Mat, int)`
* `void cv::addText(Mat, String, Point, String, int, Scalar, int, int, int)`
* `void cv::addText(Mat, String, Point, String, int, Scalar, int, int, int)`
* `void cv::addWeighted(Mat, double, Mat, double, double, Mat, int)`
* `void cv::applyColorMap(Mat, Mat, int)`
* `void cv::applyColorMap(Mat, Mat, Mat)`
* `void cv::approxPolyDP(Mat, Mat, double, bool)`
* `void cv::arrowedLine(Mat, Point, Point, Scalar, int, int, int, double)`
* `void cv::batchDistance(Mat, Mat, Mat, int, Mat, int, int, Mat, int, bool)`
* `void cv::bilateralFilter(Mat, Mat, int, double, double, int)`
* `void cv::bitwise_and(Mat, Mat, Mat, Mat)`
* `void cv::bitwise_not(Mat, Mat, Mat)`
* `void cv::bitwise_or(Mat, Mat, Mat, Mat)`
* `void cv::bitwise_xor(Mat, Mat, Mat, Mat)`
* `void cv::blendLinear(Mat, Mat, Mat, Mat, Mat)`
* `void cv::blur(Mat, Mat, Size, Point, int)`
* `int cv::borderInterpolate(int, int, int)`
* `void cv::boxFilter(Mat, Mat, int, Size, Point, bool, int)`
* `void cv::calcCovarMatrix(Mat, Mat, Mat, int, int)`
* `void cv::cartToPolar(Mat, Mat, Mat, Mat, bool)`
* `bool cv::checkChessboard(Mat, Size)`
* `bool cv::checkHardwareSupport(int)`
* `void cv::circle(Mat, Point, int, Scalar, int, int, int)`
* `bool cv::clipLine(Rect, Point, Point)`
* `void cv::compare(Mat, Mat, Mat, int)`
* `void cv::completeSymm(Mat, bool)`
* `void cv::composeRT(Mat, Mat, Mat, Mat, Mat, Mat, Mat, Mat, Mat, Mat, Mat, Mat, Mat, Mat)`
* `void cv::computeCorrespondEpilines(Mat, int, Mat, Mat)`
* `int cv::connectedComponents(Mat, Mat, int, int)`
* `int cv::connectedComponents(Mat, Mat, int, int, int)`
* `int cv::connectedComponentsWithStats(Mat, Mat, Mat, Mat, int, int)`
* `int cv::connectedComponentsWithStats(Mat, Mat, Mat, Mat, int, int, int)`
* `void cv::convertFp16(Mat, Mat)`
* `void cv::convertMaps(Mat, Mat, Mat, Mat, int, bool)`
* `void cv::convertPointsFromHomogeneous(Mat, Mat)`
* `void cv::convertPointsToHomogeneous(Mat, Mat)`
* `void cv::convertScaleAbs(Mat, Mat, double, double)`
* `void cv::convexHull(Mat, Mat, bool, bool)`
* `void cv::convexityDefects(Mat, Mat, Mat)`
* `void cv::copyMakeBorder(Mat, Mat, int, int, int, int, int, Scalar)`
* `void cv::copyTo(Mat, Mat, Mat)`
* `void cv::cornerEigenValsAndVecs(Mat, Mat, int, int, int)`
* `void cv::cornerHarris(Mat, Mat, int, int, double, int)`
* `void cv::cornerMinEigenVal(Mat, Mat, int, int, int)`
* `void cv::correctMatches(Mat, Mat, Mat, Mat, Mat)`
* `int cv::countNonZero(Mat)`
* `void cv::createHanningWindow(Mat, Size, int)`
* `void cv::cvtColor(Mat, Mat, int, int)`
* `void cv::cvtColorTwoPlane(Mat, Mat, Mat, int)`
* `void cv::dct(Mat, Mat, int)`
* `void cv::decolor(Mat, Mat, Mat)`
* `void cv::decomposeEssentialMat(Mat, Mat, Mat, Mat)`
* `void cv::decomposeProjectionMatrix(Mat, Mat, Mat, Mat, Mat, Mat, Mat, Mat)`
* `void cv::demosaicing(Mat, Mat, int, int)`
* `void cv::destroyAllWindows()`
* `void cv::destroyWindow(String)`
* `void cv::dft(Mat, Mat, int, int)`
* `void cv::dilate(Mat, Mat, Mat, Point, int, int, Scalar)`
* `void cv::displayOverlay(String, String, int)`
* `void cv::displayStatusBar(String, String, int)`
* `void cv::distanceTransform(Mat, Mat, int, int, int)`
* `void cv::distanceTransform(Mat, Mat, Mat, int, int, int)`
* `void cv::divide(Mat, Mat, Mat, double, int)`
* `void cv::divide(double, Mat, Mat, int)`
* `void cv::drawChessboardCorners(Mat, Size, Mat, bool)`
* `void cv::drawMarker(Mat, Point, Scalar, int, int, int, int)`
* `bool cv::eigen(Mat, Mat, Mat)`
* `void cv::eigenNonSymmetric(Mat, Mat, Mat)`
* `void cv::ellipse(Mat, Point, Size, double, double, double, Scalar, int, int, int)`
* `void cv::equalizeHist(Mat, Mat)`
* `void cv::erode(Mat, Mat, Mat, Point, int, int, Scalar)`
* `int cv::estimateAffine3D(Mat, Mat, Mat, Mat, double, double)`
* `int cv::estimateTranslation3D(Mat, Mat, Mat, Mat, double, double)`
* `void cv::exp(Mat, Mat)`
* `void cv::extractChannel(Mat, Mat, int)`
* `void cv::fillConvexPoly(Mat, Mat, Scalar, int, int)`
* `void cv::filter2D(Mat, Mat, int, Mat, Point, double, int)`
* `void cv::filterSpeckles(Mat, double, int, double, Mat)`
* `bool cv::find4QuadCornerSubpix(Mat, Mat, Size)`
* `bool cv::findChessboardCorners(Mat, Size, Mat, int)`
* `bool cv::findChessboardCornersSB(Mat, Size, Mat, int)`
* `bool cv::findChessboardCornersSB(Mat, Size, Mat, int, Mat)`
* `Mat cv::findEssentialMat(Mat, Mat, Mat, int, double, double, Mat)`
* `Mat cv::findEssentialMat(Mat, Mat, Mat, Mat, Mat, Mat, int, double, double, Mat)`
* `Mat cv::findFundamentalMat(Mat, Mat, int, double, double, int, Mat)`
* `Mat cv::findFundamentalMat(Mat, Mat, int, double, double, Mat)`
* `Mat cv::findHomography(Mat, Mat, int, double, Mat, int, double)`
* `void cv::findNonZero(Mat, Mat)`
* `void cv::fitLine(Mat, Mat, int, double, double, double)`
* `void cv::flip(Mat, Mat, int)`
* `void cv::gemm(Mat, Mat, double, Mat, double, Mat, int)`
* `Mat cv::getAffineTransform(Mat, Mat)`
* `Mat cv::getDefaultNewCameraMatrix(Mat, Size, bool)`
* `void cv::getDerivKernels(Mat, Mat, int, int, int, bool, int)`
* `Mat cv::getGaborKernel(Size, double, double, double, double, double, int)`
* `Mat cv::getGaussianKernel(int, double, int)`
* `int cv::getLogLevel()`
* `int cv::getNumThreads()`
* `int cv::getNumberOfCPUs()`
* `int cv::getOptimalDFTSize(int)`
* `Mat cv::getPerspectiveTransform(Mat, Mat, int)`
* `Mat cv::getStructuringElement(int, Size, Point)`
* `int cv::getThreadNum()`
* `int cv::getTrackbarPos(String, String)`
* `int cv::getVersionMajor()`
* `int cv::getVersionMinor()`
* `int cv::getVersionRevision()`
* `void cv::goodFeaturesToTrack(Mat, Mat, int, double, double, Mat, int, bool, double)`
* `void cv::goodFeaturesToTrack(Mat, Mat, int, double, double, Mat, int, int, bool, double)`
* `void cv::goodFeaturesToTrack(Mat, Mat, int, double, double, Mat, Mat, int, int, bool, double)`
* `void cv::grabCut(Mat, Mat, Rect, Mat, Mat, int, int)`
* `bool cv::haveImageReader(String)`
* `bool cv::haveImageWriter(String)`
* `bool cv::haveOpenVX()`
* `void cv::idct(Mat, Mat, int)`
* `void cv::idft(Mat, Mat, int, int)`
* `Mat cv::imdecode(Mat, int)`
* `Mat cv::imread(String, int)`
* `void cv::imshow(String, Mat)`
* `bool cv::imwrite(String, Mat, vector_int)`
* `void cv::inRange(Mat, Mat, Mat, Mat)`
* `void cv::initUndistortRectifyMap(Mat, Mat, Mat, Mat, Size, int, Mat, Mat)`
* `void cv::inpaint(Mat, Mat, Mat, double, int)`
* `void cv::insertChannel(Mat, Mat, int)`
* `void cv::integral(Mat, Mat, int)`
* `void cv::integral(Mat, Mat, Mat, int, int)`
* `void cv::integral(Mat, Mat, Mat, Mat, int, int)`
* `void cv::invertAffineTransform(Mat, Mat)`
* `bool cv::isContourConvex(Mat)`
* `void cv::line(Mat, Point, Point, Scalar, int, int, int)`
* `void cv::log(Mat, Mat)`
* `void cv::magnitude(Mat, Mat, Mat)`
* `void cv::matMulDeriv(Mat, Mat, Mat, Mat)`
* `void cv::matchTemplate(Mat, Mat, Mat, int, Mat)`
* `void cv::max(Mat, Mat, Mat)`
* `void cv::meanStdDev(Mat, Mat, Mat, Mat)`
* `void cv::medianBlur(Mat, Mat, int)`
* `void cv::min(Mat, Mat, Mat)`
* `void cv::morphologyEx(Mat, Mat, int, Mat, Point, int, int, Scalar)`
* `void cv::moveWindow(String, int, int)`
* `void cv::mulSpectrums(Mat, Mat, Mat, int, bool)`
* `void cv::mulTransposed(Mat, Mat, bool, Mat, double, int)`
* `void cv::multiply(Mat, Mat, Mat, double, int)`
* `void cv::namedWindow(String, int)`
* `void cv::normalize(Mat, Mat, double, double, int, int, Mat)`
* `void cv::patchNaNs(Mat, double)`
* `void cv::perspectiveTransform(Mat, Mat, Mat)`
* `void cv::phase(Mat, Mat, Mat, bool)`
* `void cv::polarToCart(Mat, Mat, Mat, Mat, bool)`
* `int cv::pollKey()`
* `void cv::pow(Mat, double, Mat)`
* `void cv::preCornerDetect(Mat, Mat, int, int)`
* `void cv::projectPoints(Mat, Mat, Mat, Mat, Mat, Mat, Mat, double)`
* `void cv::putText(Mat, String, Point, int, double, Scalar, int, int, bool)`
* `void cv::pyrDown(Mat, Mat, Size, int)`
* `void cv::pyrUp(Mat, Mat, Size, int)`
* `void cv::randn(Mat, Mat, Mat)`
* `void cv::randu(Mat, Mat, Mat)`
* `Mat cv::readOpticalFlow(String)`
* `int cv::recoverPose(Mat, Mat, Mat, Mat, Mat, Mat, Mat)`
* `int cv::recoverPose(Mat, Mat, Mat, Mat, Mat, Mat, double, Mat, Mat)`
* `void cv::rectangle(Mat, Point, Point, Scalar, int, int, int)`
* `void cv::rectangle(Mat, Rect, Scalar, int, int, int)`
* `void cv::reduce(Mat, Mat, int, int, int)`
* `void cv::remap(Mat, Mat, Mat, Mat, int, int, Scalar)`
* `void cv::repeat(Mat, int, int, Mat)`
* `void cv::reprojectImageTo3D(Mat, Mat, Mat, bool, int)`
* `void cv::resize(Mat, Mat, Size, double, double, int)`
* `void cv::resizeWindow(String, int, int)`
* `void cv::resizeWindow(String, Size)`
* `void cv::rotate(Mat, Mat, int)`
* `void cv::scaleAdd(Mat, double, Mat, Mat)`
* `void cv::seamlessClone(Mat, Mat, Mat, Point, Mat, int)`
* `void cv::sepFilter2D(Mat, Mat, int, Mat, Mat, Point, double, int)`
* `void cv::setIdentity(Mat, Scalar)`
* `int cv::setLogLevel(int)`
* `void cv::setNumThreads(int)`
* `void cv::setRNGSeed(int)`
* `void cv::setTrackbarMax(String, String, int)`
* `void cv::setTrackbarMin(String, String, int)`
* `void cv::setTrackbarPos(String, String, int)`
* `void cv::setUseOpenVX(bool)`
* `void cv::setUseOptimized(bool)`
* `void cv::setWindowProperty(String, int, double)`
* `void cv::setWindowTitle(String, String)`
* `bool cv::solve(Mat, Mat, Mat, int)`
* `int cv::solveCubic(Mat, Mat)`
* `int cv::solveLP(Mat, Mat, Mat)`
* `bool cv::solvePnP(Mat, Mat, Mat, Mat, Mat, Mat, bool, int)`
* `void cv::sort(Mat, Mat, int)`
* `void cv::sortIdx(Mat, Mat, int)`
* `void cv::spatialGradient(Mat, Mat, Mat, int, int)`
* `void cv::sqrBoxFilter(Mat, Mat, int, Size, Point, bool, int)`
* `void cv::sqrt(Mat, Mat)`
* `int cv::startWindowThread()`
* `bool cv::stereoRectifyUncalibrated(Mat, Mat, Mat, Size, Mat, Mat, double)`
* `void cv::subtract(Mat, Mat, Mat, Mat, int)`
* `void cv::transform(Mat, Mat, Mat)`
* `void cv::transpose(Mat, Mat)`
* `void cv::triangulatePoints(Mat, Mat, Mat, Mat, Mat)`
* `void cv::undistort(Mat, Mat, Mat, Mat, Mat)`
* `void cv::undistortPoints(Mat, Mat, Mat, Mat, Mat, Mat)`
* `bool cv::useOpenVX()`
* `bool cv::useOptimized()`
* `void cv::validateDisparity(Mat, Mat, int, int, int)`
* `int cv::waitKey(int)`
* `int cv::waitKeyEx(int)`
* `void cv::warpAffine(Mat, Mat, Mat, Size, int, int, Scalar)`
* `void cv::warpPerspective(Mat, Mat, Mat, Size, int, int, Scalar)`
* `void cv::watershed(Mat, Mat)`
* `bool cv::writeOpticalFlow(String, Mat)`

