cmake_minimum_required(VERSION 3.10)
project(ray_tracer)

set(CMAKE_CXX_STANDARD 17)

add_executable(ray_tracer main.cc
        vec3.h
        color.h
        ray.h
        hittable.h
        sphere.h
        hittable_list.h
        hittable_list.h
        rtweekend.h
        interval.h
        camera.h)