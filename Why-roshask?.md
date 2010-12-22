Why roshask?
==========

Depending on who you are, the question of why you might want to use roshask can be answered in several ways. Some people may just want to use Haskell to interoperate with services mediated by ROS because they like Haskell, or want to make use of some library already written in Haskell. But the primary benefit of using roshask is what it provides for software design.

First-class Topics
--------------------------

Most software frameworks providing architectural support similar to what ROS provides -- discrete processes or nodes loosely coupled by message-based communication channels -- make the production of messages very opaque. One might write something like this in Python (from a [ROS tutorial](http://www.ros.org/wiki/ROS/Tutorials/WritingPublisherSubscriber%28python%29)):
```python
  while not rospy.is_shutdown():
    str = "hello world %s"%rospy.get_time()
    rospy.loginfo(str)
    pub.publish(String(str))
    rospy.sleep(1.0)
```

The problem with this block of code is that it is hard to give it a descriptive type. The issue is that the publishing *action* effectively has a `void` return type, which makes it extremely difficult to pass around what might otherwise be seen as Topic generators.

First-class Plumbing
------------------------------

The way a Node interfaces with the rest of the world may be thought of as its *plumbing*: there are input pipes, there are output pipes, and they each flow in or out of particular sections of code. This is primarily a **declarative** aspect of ROS component design that is defined almost entirely in terms of `advertise` and `subscribe` parts. By separating this plumbing declaration from any notion of an executable program, these interconnection specifications may be combined with other specifications to build up a larger specification.

