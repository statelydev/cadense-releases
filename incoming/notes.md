Magic Mask rework: the AI runs on the graphics card in its own process (DirectML on Windows, Core ML on Mac), frames are read as one stream, a lighter tracker (SAM 2.1 Small) does tracking, ViTMatte keeps hair and edge detail with solid insides, and each track writes a timing log (Help > Export Diagnostics).

Built from 2726a04cf747b1ebd1a0ddcc97b1856d6d4f95c4.
