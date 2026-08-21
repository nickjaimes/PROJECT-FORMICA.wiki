pythonimport random

class AntColonyOptimization:
    def __init__(self, distances, n_ants, n_best, n_iterations, decay, alpha=1.0, beta=2.0):
        """
        Initializes the ACO algorithm.
        distances: 2D array/matrix representing distance between cities
        n_ants: Number of ants running per iteration
        n_best: Number of top ants that deposit pheromones
        n_iterations: Number of iterations
        decay: Rate at which pheromone evaporates (0 to 1)
        alpha: Importance of pheromone (exponent)
        beta: Importance of distance/heuristic (exponent)
        """
        self.distances  = distances
        self.pheromone = [[1 / (len(distances) * len(distances)) for _ in range(len(distances))] for _ in range(len(distances))]
        self.all_inds = range(len(distances))
        self.n_ants = n_ants
        self.n_best = n_best
        self.n_iterations = n_iterations
        self.decay = decay
        self.alpha = alpha
        self.beta = beta

    def run(self):
        shortest_path = None
        all_time_shortest_path = ("placeholder", float('inf'))
        
        for i in range(self.n_iterations):
            all_paths = self.gen_all_paths()
            self.spread_phermone(all_paths, self.n_best, shortest_path=shortest_path)
            shortest_path = min(all_paths, key=lambda x: x[1])
            
            if shortest_path[1] < all_time_shortest_path[1]:
                all_time_shortest_path = shortest_path
                
            # Pheromone decay/evaporation
            self.pheromone = [[self.pheromone[r][c] * self.decay for c in range(len(self.pheromone[0]))] for r in range(len(self.pheromone))]
            
        return all_time_shortest_path

    def spread_phermone(self, all_paths, n_best, shortest_path):
        sorted_paths = sorted(all_paths, key=lambda x: x[1])
        for path, dist in sorted_paths[:n_best]:
            for move in path:
                self.pheromone[move[0]][move[1]] += 1.0 / self.distances[move[0]][move[1]]

    def gen_path_dist(self, path):
        total_dist = 0
        for move in path:
            total_dist += self.distances[move[0]][move[1]]
        return total_dist

    def gen_all_paths(self):
        all_paths = []
        for i in range(self.n_ants):
            path = self.gen_path(0)
            all_paths.append((path, self.gen_path_dist(path)))
        return all_paths

    def gen_path(self, start):
        path = []
        visited = set()
        visited.add(start)
        prev = start
        for i in range(len(self.distances) - 1):
            move = self.pick_move(self.pheromone[prev], self.distances[prev], visited)
            path.append((prev, move))
            prev = move
            visited.add(move)
        path.append((prev, start)) # Back to start
        return path

    def pick_move(self, pheromone, dist, visited):
        pheromone = list(pheromone)
        # Apply local heuristic: inverse of distance (1/d)
        row = [((pheromone[i] ** self.alpha) * ((1.0 / dist[i]) ** self.beta)) if i not in visited else 0 for i in range(len(dist))]
        
        norm_row = [float(i) / sum(row) for i in row]
        move = self.random_choices(self.all_inds, weights=norm_row)[0]
        return move

    def random_choices(self, population, weights):
        """Simple native implementation of random.choices for clean execution"""
        total_weight = sum(weights)
        cum_weights = []
        cum_sum = 0
        for w in weights:
            cum_sum += w
            cum_weights.append(cum_sum)
        
        num = random.uniform(0, total_weight)
        for i, cw in enumerate(cum_weights):
            if num < cw:
                return [population[i]]
        return [population[-1]]

# Example execution simulating 4 server locations (nodes)
if __name__ == "__main__":
    # Distance matrix between 4 nodes (0, 1, 2, 3)
    # Inf represents the distance to itself
    inf = float('inf')
    distances = [
        [inf, 2, 10, 15],
        [2, inf, 4, 8],
        [10, 4, inf, 3],
        [15, 8, 3, inf]
    ]

    aco = AntColonyOptimization(distances, n_ants=10, n_best=3, n_iterations=20, decay=0.5)
    best_route, shortest_distance = aco.run()
    
    print(f"Shortest Route Found: {best_route}")
    print(f"Total Path Distance/Cost: {shortest_distance}")