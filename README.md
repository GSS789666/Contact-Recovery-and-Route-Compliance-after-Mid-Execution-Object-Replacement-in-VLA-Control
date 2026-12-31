# Contact Recovery and Route Compliance after Mid-Execution Object Replacement in Vision–Language–Action Control

Shengshuo Gong and Oleg Olegovich Varlamov

## Files for the paper

The version used for the revision is available at [commit 261e01f](https://github.com/GSS789666/Contact-Recovery-and-Route-Compliance-after-Mid-Execution-Object-Replacement-in-VLA-Control/tree/261e01f2483b964274c2d11c0e287581f41178bc). Download [R1_Source.zip](https://raw.githubusercontent.com/GSS789666/Contact-Recovery-and-Route-Compliance-after-Mid-Execution-Object-Replacement-in-VLA-Control/261e01f2483b964274c2d11c0e287581f41178bc/R1_Source.zip), [R1_Replay_Inputs.zip](https://raw.githubusercontent.com/GSS789666/Contact-Recovery-and-Route-Compliance-after-Mid-Execution-Object-Replacement-in-VLA-Control/261e01f2483b964274c2d11c0e287581f41178bc/R1_Replay_Inputs.zip) and [SHA256SUMS.txt](https://raw.githubusercontent.com/GSS789666/Contact-Recovery-and-Route-Compliance-after-Mid-Execution-Object-Replacement-in-VLA-Control/261e01f2483b964274c2d11c0e287581f41178bc/SHA256SUMS.txt) from that commit. The original 61 training and 21 development demonstrations are in [Kitchen_Demonstrations_R1.zip](https://github.com/GSS789666/Contact-Recovery-and-Route-Compliance-after-Mid-Execution-Object-Replacement-in-VLA-Control/releases/download/R1/Kitchen_Demonstrations_R1.zip), attached to [release R1](https://github.com/GSS789666/Contact-Recovery-and-Route-Compliance-after-Mid-Execution-Object-Replacement-in-VLA-Control/releases/tag/R1). The two automatically generated source archives under that tag predate the code upload. Use the named downloads above.

To inspect the code, extract R1_Source.zip and open README.md. For closed-loop replay, extract R1_Replay_Inputs.zip into the same directory. To refit the kitchen controller, start from a separate source extraction and leave both input archives compressed as described in Section 5 of the source README. The pinned external model and simulator assets are listed in study/SETUP.md.

Supplement S1 contains an offline check of 4,605 recorded continuations. Extract the supplement and run python verify_s1.py with Python 3.11 and NumPy 1.26.4.

## Files on the main branch

Source.zip and Replay_Inputs.zip are copies of the two files at the pinned commit with shorter names. SHA256SUMS.txt on this branch uses these shorter names. If following the import example from the source README with main-branch files, use the actual filename in the command.

~~~sh
python import_kitchen.py ../Replay_Inputs.zip ../Kitchen_Demonstrations_R1.zip
~~~
