# 1、二叉树的前中后序遍历

1.1 前序遍历——leetcode 144 https://leetcode-cn.com/problems/binary-tree-preorder-traversal/

> public void preOrderTraverse1(TreeNode root) {
>         if (root != null) {
>             System.out.print(root.val + "->");
>             preOrderTraverse1(root.left);
>             preOrderTraverse1(root.right);
>         }
>     }