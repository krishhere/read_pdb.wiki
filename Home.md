A simple python class and useful functions to read and manipulate pdb files.
Feel free to edit or use the functions for any your own use. Here are some example use cases.

Examples:
The module can be called using python `import`

1) 

`user_charmm_compatible(inp_file_name,out_file_name=' ')`

This function To create CHARMM compatible pdb file from regular pdb file


2)

`user_copy_coordinates(from_file,to_file,atom_list=[' N  ',' CA ',' C  ',' O  '],adjust_sidechain_coor=0)`

Suppose you have 2 pdb file of the same protein/molecule, and if you want to copy coordinates of a subset of atoms from one pdb file in to another retaining the coordinates of other atoms, then this function can be used.

3) 

`user_translate_coor(from_file,to_file,x,y,z,dist)`


4) 

`user_adjust_sidechain(inp_file_name,backbone=[' N  ',' CA ',' C  ',' O  '],param=2.5,residue_number=5000)`

If a pdb has random coordinates for sidechain atoms in all 
    residues (<residue_number), then one can use random coordinates 
    to sidechain atoms using this function.
    This will randomly place the sidechain atoms close to the backbone atoms,
    after which they can be easily energy minimized.
    param - is to set how far the sidechain atoms are from the 
    backbone atoms.

5)

`user_adjust_overlapping_atoms(inp_file_name)`

If there exists overlapping atoms in a pdb file this can hinder minimization
    using gradiant descent.
    So adjust the overlapping atoms slightly to enable minimization.

6) 

`user_segment_split(inp_file_name,var_name='raw00')`

To split a pdb into different pdbs by segment name 
Translate the coordinates in a pdb file by a distance `dist` along vector (x,y,z)