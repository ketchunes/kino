<template>
  <div>
    <div class="navbar bg-base-100 shadow-sm px-16">
      <div class="flex-1 flex gap-3">
        <a class="btn btn-ghost text-xl">StramHub</a>
        <div class="flex gap-4 items-center">
          <a class="font-semibold cursor-pointer hover:text-base-200 transition">Movies</a>
          <a class="font-semibold cursor-pointer hover:text-base-200 transition">Series</a>
          <a class="font-semibold cursor-pointer hover:text-base-200 transition">Anime</a>
          <a class="font-semibold cursor-pointer hover:text-base-200 transition">My List</a>
        </div>
      </div>
      <div class="flex gap-2">
        <input type="text" placeholder="Search" class="input input-bordered pr-48 md:w-auto" />
        <div class="dropdown dropdown-end">
          <div tabindex="0" role="button" class="btn btn-ghost btn-circle avatar">
            <div class="w-10 rounded-full">
              <img alt="Tailwind CSS Navbar component" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" />
            </div>
          </div>
          <ul tabindex="-1" class="menu menu-sm dropdown-content bg-base-100 rounded-box z-1 mt-3 w-52 p-2 shadow">
            <li>
              <a class="justify-between">
                Profile
                <span class="badge">New</span>
              </a>
            </li>
            <li><a>Settings</a></li>
            <li><a>Logout</a></li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup></script>
