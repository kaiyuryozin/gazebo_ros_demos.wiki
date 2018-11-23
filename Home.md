Welcome to the gazebo_ros_demos wiki!


ガゼボROSのデモ
著者：Dave Coleman davetcoleman@gmail.com
ライセンス：GNU General Public License、バージョン3（GPL-3.0）
GazeboとROSのインタフェースのためのロボットとコード例

チュートリアル
[ROS URDF](http://gazebosim.org/tutorials/?tut=ros_urdf)

クイックスタート
Rviz：

roslaunch rrbot_description rrbot_rviz.launch
ガゼボ：

roslaunch rrbot_gazebo rrbot_world.launch
ROSコントロール：

roslaunch rrbot_control rrbot_control.launch
移動ジョイントの例：

rostopic pub / rrbot / joint2_position_controller / command std_msgs / Float64 "data：-0.9"
開発と貢献
このレポへの貢献を歓迎し、プロジェクトをフォークしてプルリクエストをこの親レポに送り返すことをお勧めします。 ご協力いただきありがとうございます！