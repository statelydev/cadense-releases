Magic Mask tracking on Mac fixed: tracked frames were specks because the tracker was given the wrong compiled model piece after an update; each model now keeps its own. The mask tool no longer gets stuck on Reading frame (the window stopped hearing from the app after the first paused frames of a clip without a preview copy). Tracking is faster: about 4 to 6 frames a second instead of 3 on an M3 Pro, same masks, checked against the slow route every 30 frames.

Built from 9275bb3b23be42f4db05d61daba428759c0d46ea.
