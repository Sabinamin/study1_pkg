
from setuptools import setup, find_packages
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
