Welcome to HowTo CMakeLists !
OverView
CMakeList 在編譯上可以解決許多底層複雜的設定，尤其是當你使用過MakeFile去搭配其他非內建的函式庫的時候，一堆${}什麼的設定常常會讓初學者先心態炸裂，而CMakeList至少可以讓你用比較口語化的方式，達到ROS的函式庫與其他非ROS函式庫，在C++和Python之間的形成連結，省去許多麻煩。
Overall Structure and Ordering
CMakeList 的一些關鍵設定是有順序性的，就像普通的Code一樣，有時序性，如果沒有依照順序去做設定的話，在編譯的時候可能會跳出錯誤或以錯誤的方式編譯連結(然後還編譯成功，這種最恐怖)
基本上關鍵設定有這些
1.Required CMake Version(cmake_minimum_required)
2.Package Name(project())
3.Find other CMake/Catkin packages for build(find packages())
4.Enable Python module support(catkin_python_setup)
5.Message/Service/Action Generators(add_message_files(), add_service_files(), add_action_files())
6.Invoke message/service/action generator(generate_messages())
7.Specify packages build info export(catkin_packages())
8.Libraries/Executables to build(add_library()/add_executable()/target_link_libraries())
9.Tests to build(catkin_add)gtest())
10.Install rules(install())
以下就會針對各項目說明功能並提供Example Project輔助對照