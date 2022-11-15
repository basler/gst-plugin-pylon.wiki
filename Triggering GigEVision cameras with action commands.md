Basler cameras can be triggered via [hardware](https://docs.baslerweb.com/triggered-image-acquisition#hardware-triggering) or [software](https://docs.baslerweb.com/triggered-image-acquisition#software-triggering)

Among the software trigger sources, Basler GigEVision cameras support action commands.
These are specifically crafted, broadcasted network packets that can directly trigger one or multiple cameras.

The details are described in the section about [action commands](https://docs.baslerweb.com/action-commands) in the Basler Product Documentation.


## Setting up the camera to receive action command triggers
gst-plugin-pylon in version 0.4.0 is not capable to access the required parameters to configure the action command receivers in the camera.

As a workaround, a mix of property access and pfs file configuration has to be used.

This script (setup_pfs_action.py) will generate a custom pfs file with the correct settings to receive action commands:

```python
#! /usr/bin/python
import argparse

def setup_action_receiver(
   action_key: int,
   action_selector: int,
   action_group_key: int,
   action_group_mask: int,
   pfs_filename: str
):

   with open(pfs_filename,"w") as fp:
       fp.write(f"""
# {{05D8C294-F295-4dfb-9D01-096BD04049F4}}
ActionDeviceKey 0x{action_key:x}
ActionSelector  0x{action_selector:x}
ActionGroupKey  0x{action_group_key:x}
ActionGroupMask 0x{action_group_mask:x}
""")



if __name__ == "__main__":
   parser = argparse.ArgumentParser(
       prog="setup_action_cmd",
       description="Writing specified action command keys into feature persistance file",
       formatter_class=argparse.RawDescriptionHelpFormatter,
   )

   parser.add_argument(
       "ActionDeviceKey",
       type=lambda x: int(x,0),
       help="The application device key that allows the device to check the validity of action commands.",
   )
   parser.add_argument(
       "ActionGroupKey",
       type=lambda x: int(x,0),
       help="The key that the device will use to validate the action on reception of the action protocol message.",
   )
   parser.add_argument(
       "ActionGroupMask",
       type=lambda x: int(x,0),
       help="The mask that the device will use to match the received action message with ( matching bits trigger action ).",
   )
   parser.add_argument(
       "-f",
       "--filename",
       type=str,
       help="filename of pfs file to store settings",
       dest="pfs_filename",
       default="action_1.pfs"
   )     
   args = parser.parse_args()


   setup_action_receiver(
       args.ActionDeviceKey,
       1,
       args.ActionGroupKey,
       args.ActionGroupMask,
       args.pfs_filename
   )
```


To set up the pfs file with these settings:

* Action Device Key: 0x1234
* Action Group Key: 0x0001
* Action Group Mask: 0x0001

the script has to be called as:

`setup_action_pfs.py 0x1234 0x0001 0x0001`

and will save a pfs file `action_1.pfs` in the current directory


## Set up a triggered gstreamer pipeline

As described in the last section, the camera has to be configured to receive action commands via pfs file load.
Which specific trigger is activated by the action commands can be set in gstreamer properties

This pipeline will start pylonsrc to start a new frame on every received action command:

```
gst-launch-1.0 pylonsrc \
		pfs-location=action_1.pfs \
		cam::TriggerMode-FrameStart=On \
		cam::TriggerSource-FrameStart=Action1 \
		! autovideosink
```

## Generate Action Commands

Currently, `pylonsrc` has no capability to generate action commands.

The easiest option to generate action commands is by using [pypylon](https://github.com/basler/pypylon) the python binding to the Basler pylon SDK.
On most platforms a `pip3 install pypylon` should work.

The following script ( trigger_action_cmd.py ) will generate single or repeated action commands and will optionally wait for a device acknowledge

```python
#! /usr/bin/python
import argparse
import pypylon.pylon as py
import time

tl_factory = py.TlFactory.GetInstance()

# get the gige transport layer to access action_command routines
gige_tl = tl_factory.CreateTl("BaslerGigE")


def send_action_cmd(
   action_key: int,
   action_group_key: int,
   action_group_mask: int,
   wait_for_n_ack: int = 0,
   timeout_ms: int = 1000,
):

   # possible results for issuing an action command
   act_cmd_status_strings = {
       py.GigEActionCommandStatus_Ok: "The device acknowledged the command",
       py.GigEActionCommandStatus_NoRefTime: "The device is not synchronized to a master clock",
       py.GigEActionCommandStatus_Overflow: "The action commands queue is full",
       py.GigEActionCommandStatus_ActionLate: "The requested action time was at a point in time that is in the past",
   }

   # Using default value of "255.255.255.255" for fourth
   # parameter 'broadcastAddress'.
   act_cmd = gige_tl.ActionCommand(action_key, action_group_key, action_group_mask)

   if wait_for_n_ack > 0:
       # use waiting variant on even counter
       # wait_for_n_ack == number of cameras that should return with an ack
       ok, results = act_cmd.IssueWait(timeout_ms, wait_for_n_ack)
       result_info = []
       for ip_addr, status in results:
           result_info.append((ip_addr, act_cmd_status_strings[status]))

       return ok, results

   else:
       ok = act_cmd.IssueNoWait()
       return ok, []


if __name__ == "__main__":
   parser = argparse.ArgumentParser(
       prog="trigger_via_action_cmd",
       description="Send trigger signals via action command",
   )

   parser.add_argument(
       "ActionDeviceKey",
       type=lambda x: int(x, 0),
       help="The application device key that allows the device to check the validity of action commands.",
   )
   parser.add_argument(
       "ActionGroupKey",
       type=lambda x: int(x, 0),
       help="The group key to transfer with the action command.",
   )
   parser.add_argument(
       "ActionGroupMask",
       type=lambda x: int(x, 0),
       help="The group bit mask to transfer with the action command.",
   )
   parser.add_argument(
       "-r",
       "--repeat_ms",
       type=int,
       help="Repeat trigger every repeat_ms.",
       dest="repeat_ms",
   )
   parser.add_argument(
       "-a",
       "--ack_count",
       type=int,
       help="Number of acknowledges to wait for. If the trigger will reach e.g. 5 cameras -> --ack_count 5",
       dest="ack_count",
       default=0,
   )
   args = parser.parse_args()

   if args.repeat_ms is None:
       ok, results = send_action_cmd(
           args.ActionDeviceKey,
           args.ActionGroupKey,
           args.ActionGroupMask,
           args.ack_count,
       )
       print(f"Success: {ok}")
       for r in results:
           print(r)
   else:
       print(f"Repeat sending trigger every {args.repeat_ms}ms\nabort with ^C")
       while True:
           ok, results = send_action_cmd(
               args.ActionDeviceKey,
               args.ActionGroupKey,
               args.ActionGroupMask,
               args.ack_count,
           )
           print(f"Success: {ok}")
           for r in results:
               print(r)
           time.sleep(args.repeat_ms * 1e-3)
```


To trigger the pipeline that has been launched in the section above

`python trigger_via_action_cmd.py 0x1234 0x1 0x1 -r 1000 -a 1`

Send an action command with

* ActionDeviceKey 0x1234
* ActionGroupKey 0x1
* ActionGroupMask 0x1

every 1000ms and wait after each action command for an ACK message from one camera


