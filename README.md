colcon build --packages-select super_Kirill1_study_pkg
source install/setup.zsh
ros2 pkg executables super_Kirill1_study_pkg
# study1_pkg
printf "protocol=https\nhost=github.com\n\n" | git credential reject
git remote set-url origin https://Sabinamin@github.com/Sabinamin/study1_pkg.git
это 
printf "protocol=https\nhost=github.com\n\n" | git credential reject
git remote set-url origin https://github.com/Sabinamin/study1_pkg.git
git pull origin main --allow-unrelated-histories
git pull --no-rebase origin main --allow-unrelated-histories
cd ~/ros2_3492_ws/src/super_Kirill1_study_pkg

import rclpy
from rclpy.node import Node
from std_msgs.msg import Float32, String


class TemperatureMonitor(Node):
    def __init__(self):
        super().__init__('temperature_monitor')

        self.declare_parameter('min_temperature', 10.0)
        self.declare_parameter('max_temperature', 40.0)

        self.min_temp = self.get_parameter('min_temperature').value
        self.max_temp = self.get_parameter('max_temperature').value

        self.pub = self.create_publisher(
            String, '/temperature_status', 10
        )

        self.sub = self.create_subscription(
            Float32, '/temperature', self.callback, 10
        )

    def callback(self, msg):
        if msg.data < self.min_temp:
            status = 'LOW'
        elif msg.data <= self.max_temp:
            status = 'NORMAL'
        else:
            status = 'HIGH'

        result = String()
        result.data = status
        self.pub.publish(result)


def main():
    rclpy.init()
    node = TemperatureMonitor()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
    'temperature_monitor = study_pkg.temperature_monitor:main',
    'temperature_monitor = super_Kirill1_study_pkg.temperature_monitor:main',

from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node
from launch_ros.parameter_descriptions import ParameterValue


def generate_launch_description():

    freq_arg = DeclareLaunchArgument(
        'frequency',
        default_value='5.0'
    )

    min_arg = DeclareLaunchArgument(
        'min_temperature',
        default_value='10.0'
    )

    max_arg = DeclareLaunchArgument(
        'max_temperature',
        default_value='40.0'
    )

    topic_arg = DeclareLaunchArgument(
        'topic_name',
        default_value='/temperature'
    )

    frequency = LaunchConfiguration('frequency')
    min_temp = LaunchConfiguration('min_temperature')
    max_temp = LaunchConfiguration('max_temperature')
    topic = LaunchConfiguration('topic_name')

    return LaunchDescription([
        freq_arg,
        min_arg,
        max_arg,
        topic_arg,

        Node(
            package='study_pkg',
            executable='temperature_publisher',
            parameters=[{
                'frequency': ParameterValue(frequency, value_type=float),
                'topic_name': topic
            }],
            output='screen'
        ),

        Node(
            package='study_pkg',
            executable='temperature_monitor',
            parameters=[{
                'min_temperature': ParameterValue(min_temp, value_type=float),
                'max_temperature': ParameterValue(max_temp, value_type=float),
                'topic_name': topic
            }],
            output='screen'
        )
    ])

from setuptools import find_packages, setup
from glob import glob
import os

package_name = 'super_Kirill1_study_pkg'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        (os.path.join('share', package_name, 'launch'),
            glob('launch/*.launch.py')),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='igsp-01',
    maintainer_email='sabina@example.com',
    description='ROS 2 laboratory works',
    license='TODO: License declaration',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'second_node = super_Kirill1_study_pkg.scripts.second_node:main',
            'talker = super_Kirill1_study_pkg.scripts.talker:main',
            'listener = super_Kirill1_study_pkg.scripts.listener:main',
            'even_pub = super_Kirill1_study_pkg.scripts.even_number_publisher:main',
            'overflow_listener = super_Kirill1_study_pkg.scripts.overflow_listener:main',
            'temperature_monitor = super_Kirill1_study_pkg.scripts.temperature_monitor:main',
        ],
    },
)
ros2 pkg executables super_Kirill1_study_pkg
cd ~/ros2_3492_ws
grep -n temperature_monitor ~/ros2_3492_ws/src/super_Kirill1_study_pkg/setup.py
