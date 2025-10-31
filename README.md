import { exec } from "child_process";
import * as fs from "fs";
import * as path from "path";
import { fileURLToPath } from "url";
import { promisify } from "util";

const execAsync = promisify(exec);

// Get the absolute path to the script directory
const SCRIPT_DIR = path.dirname(fileURLToPath(import.meta.url));
const GITHUB_REPO = "https://github.com/zama-ai/fhevm-hardhat-template.git";

// Path to the packages directory
const packagesDir = path.join(SCRIPT_DIR, "../packages");
// <root>/packages/fhevm-hardhat-template
const TARGET_DIR = path.join(packagesDir, "fhevm-hardhat-template");
// <root>/packages/site
const SITE_DIR = path.join(packagesDir, "site");

function checkDir(d: string) {
  if (!fs.existsSync(d)) {
    console.error(`Directory ${d} does not exist.`);
    process.exit(1);
  }
}

/**
 * Run a command and stream stdout/stderr to the current process.
 * Uses exec with a working directory option so it works cross-platform.
 */
async function runCommand(cmd: string, cwd?: string) {
  console.log(`> ${cmd}${cwd ? `  (cwd: ${cwd})` : ""}`);
  try {
    // Using execAsync so we can await; streaming is done by piping child process directly for large output
    return await new Promise<void>((resolve, reject) => {
      const child = exec(cmd, { cwd, windowsHide: true }, (err, _stdout, stderr) => {
        if (err) {
          const message = stderr?.toString() || err.message;
          reject(new Error(message));
        } else {
          resolve();
        }
      });

      if (child.stdout) {
        child.stdout.pipe(process.stdout);
      }
      if (child.stderr) {
        child.stderr.pipe(process.stderr);
      }
    });
  } catch (err) {
    throw err;
  }
}

export async function npmInstall() {
  console.log(`Starting npm install in packages...`);

  // Validate packages dir and target/site dirs
  checkDir(packagesDir);
  checkDir(TARGET_DIR);
  checkDir(SITE_DIR);

  try {
    // Run npm install in target and site packages separately to ensure proper installs and correct cwd
    // First in fhevm-hardhat-template
    await runCommand("npm install", TARGET_DIR);

    // Then in site (if you'd rather install at repo root, change cwd accordingly)
    await runCommand("npm install", SITE_DIR);

    // Optionally install root dependencies (uncomment if desired)
    // await runCommand("npm install", SCRIPT_DIR); // or path.join(SCRIPT_DIR, "..")
    console.log("npm install completed successfully in packages.");
  } catch (err) {
    console.error("npm install failed:", err instanceof Error ? err.message : err);
    process.exit(1);
  }
}

export async function installFhevmHardhatTemplate() {
  // Exit if ./packages does not exist
  checkDir(packagesDir);

  // Check if the target directory already exists
  if (fs.existsSync(TARGET_DIR)) {
    console.log(`Directory ${TARGET_DIR} already exists. Skipping git clone.`);
    return;
  }

  // Clone the repository if the directory doesn't exist
  console.log(`Cloning the repository ${GITHUB_REPO} into ${TARGET_DIR}`);

  try {
    // Use a shallow clone to speed things up
    await runCommand(`git clone --depth 1 ${GITHUB_REPO} "${TARGET_DIR}"`);

    // Remove the .git directory to detach the repository (if present)
    const gitDir = path.join(TARGET_DIR, ".git");
    if (fs.existsSync(gitDir)) {
      // fs.rmSync is available in Node 14+. Fallback to rimraf could be used if needed.
      fs.rmSync(gitDir, { recursive: true, force: true });
      console.log("Detached .git from the cloned repository.");
    }
    console.log("Repository cloned successfully.");
  } catch (err) {
    console.error("Failed to clone the repository. Exiting.", err instanceof Error ? err.message : err);
    process.exit(1);
  }
}

export async function install() {
  // git clone into <root>/packages
  await installFhevmHardhatTemplate();
  // npm install in package subdirs
  await npmInstall();
}

// When run directly, execute install()
if (import.meta.url === `file://${process.argv[1]}` || process.argv[1]?.endsWith("install-packages.ts")) {
  install().catch((err) => {
    console.error("Install script failed:", err instanceof Error ? err.message : err);
    process.exit(1);
  });
}
