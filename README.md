# Social Network Project
**Authors:**  
- Misloschi Alexandra Corina – 314 CA 2023-2024  
- Vasile Adina Mihaela – 314 CA 2023-2024  

---

## Overview
This project implements a social network system with the following features:  
1. User management and friendships using graphs  
2. Post and repost management using doubly-linked lists of generic trees  
3. User feed visualization, profile browsing, and clique detection  

The system is divided into three main tasks, each building on the previous one.  

---

## Task 1 – Friendship Graph
- Users are represented as nodes (`user_node_t`) with `id` and `username`.  
- Friendships are stored as adjacency lists (`friends_list_t`) within a graph (`graph_t`).  
- Key functions:  
  - `create_graph`, `add_edge`, `remove_edge` – manage the friendship graph  
  - `is_friend`, `calc_distance` – check friendship and compute shortest paths  
  - `suggestions`, `common_friends`, `most_popular` – social features  
  - `print_nr_friends`, `nr_friends` – retrieve friend counts  
  - `free_graph` – free all memory  

---

## Task 2 – Posts and Reposts
- Posts are stored in a doubly-linked list (`ll_node_t`), each node representing a post tree (`g_node_t`).  
- Each post contains:  
  - Number of likes, list of users who liked it  
  - Original or reposted post, original post ID  
  - Post ID and user ID  
  - Reposts (children in the tree)  

- Functions include:  
  - `create_post`, `create_repost`, `add_child_to_node` – create and link posts/reposts  
  - `update_likes`, `handle_likes`, `get_likes` – manage likes  
  - `find_max_likes`, `ratio` – analyze popularity  
  - `delete_post`, `delete_repost`, `delete_post_from_list` – remove posts/reposts  
  - `lca`, `find_common_repost` – find common ancestors in repost trees  
  - `free_list`, `delete_tree` – free memory  

---

## Task 3 – Feed, Profile, and Cliques
- Displays user feed, profiles, and detects cliques.  
- Reuses posts and reposts structure for efficient traversal.  

- Functions include:  
  - `show_feed` – display the latest posts from the user and friends  
  - `traverse_repost_tree`, `get_post_title_from_repost` – manage repost lookups  
  - `view_profile` – show all posts/reposts by a user  
  - `show_friends_that_reposted` – list friends who reposted a post  
  - `is_clique`, `find_largest_clique`, `show_group` – detect and display the largest clique of friends  

---

## Project Highlights
- Efficient memory management using graphs and trees  
- Supports social network functionalities: friendships, posts, likes, reposts, feeds  
- Clique detection to identify closely connected friend groups  

---

## Build & Run

### Build
Compile all executables with:

```bash
make
```
Generates:
- friends → Task 1 (friend management)
- posts → Task 2 (posts & reposts)
- feed → Task 3 (feed & profiles)

### Run
Execute any task with:
```bash
./friends
./posts
./feed
```

### Clean
Remove compiled files:
```bash
make clean
```
